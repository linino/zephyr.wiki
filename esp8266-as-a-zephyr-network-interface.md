# Overview

There are 3 processors on the primo and primo mini boards: an esp8266 (providing wifi connectivity), a nordic nrf52832 or nrf52840 cortex-m4 (main processor) and an stm32 (debug interface, IR led). Zephyr will run on the nrf52. The goal is providing zephyr with a wireless network interface. Physical communication medium is an spi bus where the esp8266 acts as a master and the nrf52 is a slave. Besides the standard spi wires (clock, miso, mosi, cs), an extra line allows the nrf52 to request attention from the esp8266 (an spi slave cannot initiate a transaction).

# Signals map (primo mini)
* `SPI CS:    NRF52 P0.12 <-> NSS_nRF <-> ESP_GPIO15 <-> ESP8266 MTD0 (pin 13)`
* `SPI MOSI:  NRF52 P1.09 <-> MOSI_nRF <-> ESP_GPIO12 <-> ESP8266 MTDI (pin 10)`
* `SPI MISO:  NRF52 P0.11 <-> MISO_nRF <-> ESP_GPIO13 <-> ESP8266 MTCK (pin 12)`
* `SPI CLK:   NRF52 P1.08 <-> SCK_nRF <-> ESP_GPIO14 <-> ESP8266 MTMS (pin 9)`
* `SLAVE READY: NRF52 P0.19 <-> SLAVE_READY <-> ESP_GPIO5 <-> ESP8266 GPIO5 (pin 24)`

# Wifi drivers in zephyr
All existing wifi drivers in zephyr rely on an external device for socket or network context offloading (see https://events.linuxfoundation.org/wp-content/uploads/2017/12/WiFi-and-Secure-Socket-Offload-in-Zephyr-Gil-Pitney-Texas-Instruments.pdf).

# Our goal
Since our board(s) have both bluetooth and wifi, we could potentially have multiple network interfaces to be supported by Zephyr, which would not be possible with sockets offloading.
Plus, the esp8266 firmware is under our control (we're writing it), and a simple esp8266 (`ieee80211_output_pbuf()`) is available for sending raw ethernet packets. So it was decided, as a first draft, to implement a simple l2 network interface which just sends and receives level 2 packets. We're also interested in supporting network management functions (scan for networks, connect, disconnect, ....).

# The main issue
At the moment, wifi network interfaces are bound to zephyr devices providing a `net_wifi_mgmt_offload` API. This can be easily verified in `subsys/net/l2/wifi/wifi_mgmt.c`. For instance, let's take the `wifi_scan()` function:

    static int wifi_scan(u32_t mgmt_request, struct net_if *iface,
    		          void *data, size_t len)
    {

            struct device *dev = net_if_get_device(iface);
            struct net_wifi_mgmt_offload *off_api =
		    (struct net_wifi_mgmt_offload *) dev->driver_api;

	    if (off_api == NULL || off_api->scan == NULL) {
		    return -ENOTSUP;
	    }
    
	    return off_api->scan(dev, scan_result_cb);
    }

As can be seen, dev->driver_api is casted to a pointer to a `truct net_wifi_mgmt_offload *` .
On the other hand, since wifi l2 is very similar to ethernet l2, we'd like to use the
ethernet l2 infrastructure (also implementing arp), but the l2 ethernet code assumes that
network interfaces are bound to devices providing an `ethernet` API. For instance
(`subsys/net/l2/ethernet/ethernet.c`):

    static int ethernet_send(struct net_if *iface, struct net_pkt *pkt)
    {
            const struct ethernet_api *api = net_if_get_device(iface)->driver_api;
	        struct ethernet_context *ctx = net_if_l2_data(iface);
            ....
    }

# Our solution
We introduce a Kconfig item named `CONFIG_NET_L2_WIFI`, which will be
enabled by non offloaded wifi drivers.
`CONFIG_NET_L2_WIFI` selects `CONFIG_NET_L2_ETHERNET`, thus enabling the
building of the l2 ethernet infrastructure.
The wifi management code shall be patched to expect ethernet like devices
when `CONFIG_NET_L2_WIFI` is defined, and we'll add some function pointers
for wifi management to `struct ethernet_api`.
So for instance, the function taking care of wifi connection will become:

    #ifndef CONFIG_NET_L2_WIFI
    static int do_wifi_connect(u32_t mgmt_request, struct device *dev,
    			   struct wifi_connect_req_params *params)
    {
	    struct net_wifi_mgmt_offload *off_api =
	     	    (struct net_wifi_mgmt_offload *) dev->driver_api;

	    if (off_api == NULL || off_api->connect == NULL) {
		    return -ENOTSUP;
	    }

	    return off_api->connect(dev, params);
    }
    #else /* CONFIG_NET_L2_WIFI */
    static int do_wifi_connect(u32_t mgmt_request, struct device *dev,
    			       struct wifi_connect_req_params *params)
    {
	    const struct ethernet_api *eth_api = dev->driver_api;
    
            if (eth_api == NULL || eth_api->wifi_connect == NULL) {
	            return -ENOTSUP;
	    }
    
            return eth_api->wifi_connect(dev, params);
     }
     #endif

    static int wifi_connect(u32_t mgmt_request, struct net_if *iface,
			    void *data, size_t len)
    {
	        struct wifi_connect_req_params *params =
		        (struct wifi_connect_req_params *)data;
	        struct device *dev = net_if_get_device(iface);

	        NET_DBG("%s %u %u %u %s %u",
		    params->ssid, params->ssid_length,
		    params->channel, params->security,
		    params->psk, params->psk_length);

	        if ((params->security > WIFI_SECURITY_TYPE_PSK) ||
	            (params->ssid_length > WIFI_SSID_MAX_LEN) ||
	            (params->ssid_length == 0U) ||
	            ((params->security == WIFI_SECURITY_TYPE_PSK) &&
	            ((params->psk_length < 8) || (params->psk_length > 64) ||
	            (params->psk_length == 0U) || !params->psk)) ||
	            ((params->channel != WIFI_CHANNEL_ANY) &&
	            (params->channel > WIFI_CHANNEL_MAX)) ||
	            !params->ssid) {
		            return -EINVAL;
	        }

	        return do_wifi_connect(mgmt_request, dev, params);
        }

        NET_MGMT_REGISTER_REQUEST_HANDLER(NET_REQUEST_WIFI_CONNECT, wifi_connect);
    
# The SPI protocol

Goals:

* Supporting both network management commands and exchange of regular network
packets.
* Full duplex (i.e.: sending and receiving network packets at the same time).
* Flexibility to allow for new functionalities in the future.
* Easy to implement both under zephyr and with no o.s.
* Reasonable performance.

Messages are split into 32 bytes sub-frames (32 is the size of the spi fifo on
the esp8266). A single spi message is divided into two main sections: a header,
which is contained in the first 32 bytes sub-frame, and some data:


Frame format:

     <------ 32 ----->|<----- 32 ----->|            |<----- 32 ----->|
     +----------------+----------------+            +----------------+
     |                |                |            |                |
     |    HEADER      |    DATA 0..31  |  ......... | DATA 32*n ...  |
     |                |                |            |                |
     +----------------+----------------+            +----------------+


Since spi is full-duplex, two 32 bytes subframes can be running on the bus
in opposite directions at the same time:

                +----------+----------+----------+
    MISO --->   |   HDR    |   DAT    |   DAT    |
                +----------+----------+----------+
                           +----------+----------+---------+
    MOSI <---              |   HDR    |   DAT    |   DAT   |
                           +----------+----------+---------+


Note that sub-frames are __always__ 32 bytes long, even though a message does
not always contain a multiple of 32 bytes.

A header is defined as follows:

    +-----------------+   0x00
    |                 |
    |       MAGIC     |              MAGIC = 0xdeadbeef
    |                 |
    +--------+-+------+   0x04
    |        | |      |
    | PROTO  |R| CODE |              PROTO = 16 bits protocol id
    |        | |      |              R = reply bit (1->reply, 0->request)
    +--------+-+------+   0x08       CODE = 15 bits request/deply code
    |        |        |
    | TRANS# |DATA LEN|              RSVD = reserved 16 bits field
    |        |        |              DATA LEN = number of data bytes
    +--------+--------+   0x0c       TRANS# = transaction number
    |                 |
    |       RSVD      |              RSVD = reserved 32 bits field
    |                 |
    +-----------------+   0x10
    |                 |
    |   PROTO RSVD    |              PROTO RSVD: reserved for specific
    |                 |              protocols
    +-----------------+   0x1f


Known protocols at the moment:

* 0x0000 : network management
* 0x0001 : actual network traffic

Examples of future protocols:

* Socket offloading
* Generic RPC
* LininoIO like
* .....


# Zephyr side implementation

A workhorse thread specifically takes care of spi transactions.
Such thread is awakened in two cases:

* When a 32 bytes sub-frame must be transmitted.
* When a slave spi transaction is completed.


Tx subframe are enqueued using a zephyr k-fifo


    network mgmt requests
    network packets
         |
         |
         V
    +---------+
    |         |
    |   tx    |
    |         |
    |  kfifo  |
    |         |
    |         |
    |         |
    +---------+           net_recv_data()
         |                       ^
          \                      |
           \                     |
            |                    |
            V                    |
    +-------------------------------+
    |                               |
    |         spi thread            |
    |                               |
    |                               |
    +-------------------------------+
                     ^
                     |
                     |
              +-------------+
              |             |
              | spis driver |
              |             |
              +-------------+

Two sources of events must be monitored. For this reason, the spi driver
is used in asynchronous (i.e. non blocking) mode, and polling is performed on
the tx kfifo and on the `k_poll_signal` used by the spi slave driver to
notify clients about transactions completion.
