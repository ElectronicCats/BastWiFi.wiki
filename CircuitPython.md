CircuitPython


`import ipaddress`
`import wifi`
`import socketpool`
`import time`
`import adafruit_requests`

`socket.set_interface(esp)`
`requests.set_socket(socket)`

`TEXT_URL = "http://wifitest.adafruit.com/testwifi/index.html"`

`print('Hello World BastWiFi!')`

`for network in wifi.radio.start_scanning_networks():`

  `print(network, network.ssid, network.channel)`

`wifi.radio.stop_scanning_networks()`
`if wifi.radio.connect("ssid", "pass"):`
    `print('Error Connected red!')`