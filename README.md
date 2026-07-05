# PCAP TCP/HTTP Packet Sniffer

C와 libpcap을 이용하여 TCP 패킷을 캡처하고, Ethernet/IP/TCP Header 정보와 HTTP Message를 출력하는 프로그램입니다.

## 출력 정보

- Ethernet Header: Source MAC, Destination MAC
- IP Header: Source IP, Destination IP
- TCP Header: Source Port, Destination Port
- HTTP Message

## Compile

gcc sniff_tcp_http.c -o sniff_tcp_http -lpcap
