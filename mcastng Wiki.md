Sample config below: 

`[global]`<br>
`basename = hub`<br>
`mifsrc = 192.168.22.33`<br>
`[servers]`<br>
`vlan9@239.125.10.3:1234	0.0.0.0:9100`<br>
`239.125.10.10:1234 0.0.0.0:9102  # Will use mifsrc to determin where to send igmp join message`<br>

***
Tuning FreeBSD

/etc/sysctl.conf
net.inet.tcp.sendspace=2097152      # Initial send socket buffer size                                                                                                       
net.inet.tcp.sendbuf_auto=0      # Enable automatic send buffer sizing                                                                                                      
net.inet.tcp.sendbuf_inc=65536      # Incrementor step size of automatic send buffer                                                                                        
net.inet.tcp.sendbuf_max=4194304                                                                                                                                            
net.inet.tcp.recvspace=2097152      # Initial receive socket buffer size                                                                                                    
net.inet.tcp.recvbuf_auto=0      # Enable automatic receive buffer sizing                                                                                                   
net.inet.tcp.recvbuf_inc=65536      # Incrementor step size of automatic receive buffer                                                                                     
net.inet.tcp.recvbuf_max=4194304                                                                                                                                            
net.inet.tcp.maxtcptw=40960      # Maximum number of compressed TCP TIME_WAIT entries                                                                                       
                                                                                                                                                                            
net.inet.tcp.rfc1323=1         # Enable rfc1323 (high performance TCP) extensions. This should be enabled if you going to use big spaces (>64k)                             
net.inet.tcp.ecn.enable=1      # (8.0+) Explicit Congestion Notification (see http://en.wikipedia.org/wiki/Explicit_Congestion_Notification)                                
net.inet.tcp.syncookies=1      # Use TCP SYN cookies if the syncache overflows                                                                                              
net.inet.tcp.syncookies_only=0      # Use only TCP SYN cookies                                                                                                              
net.inet.tcp.syncache.rexmttime=200   # retransmit timeouts                                                                                                                 
net.inet.tcp.syncache.rexmtlimit=7   # Limit on SYN/ACK retransmissions                                                                                                     
net.inet.tcp.nolocaltimewait=1      # Do not create compressed TCP TIME_WAIT entries for local connections                                                                  
net.inet.tcp.fast_finwait2_recycle=1   # FIN_WAIT_2 state fast recycle                                                                                                      
net.inet.tcp.drop_synfin=1      # Drop TCP packets with SYN+FIN set                                                                                                         
                                                                                                                                                                            
                                                                                                                                                                            
                                                                                                                                                                            
dev.em.0.rx_int_delay=200      # delays the generation of receive interrupts in units of 1.024 microseconds.                                                                
dev.em.0.tx_int_delay=200      # delays the generation of transmit interrupts in units of 1.024 microseconds.                                                               
dev.em.0.rx_abs_int_delay=1200      # limits the maximum delay in which a receive interrupt is generated.                                                                   
dev.em.0.tx_abs_int_delay=1200      # limits the maximum delay in which a transmit interrupt is generated.                                                                  
dev.em.0.rx_processing_limit=4096   # max number of rx packets to process                                                                                                   
                                                                                                                                                                            
dev.em.1.rx_int_delay=200      # delays the generation of receive interrupts in units of 1.024 microseconds.                                                                
dev.em.1.tx_int_delay=200      # delays the generation of transmit interrupts in units of 1.024 microseconds.                                                               
dev.em.1.rx_abs_int_delay=1200      # limits the maximum delay in which a receive interrupt is generated.                                                                   
dev.em.1.tx_abs_int_delay=1200      # limits the maximum delay in which a transmit interrupt is generated.                                                                  
dev.em.1.rx_processing_limit=4096   # max number of rx packets to process                                                                                                   
                                                                                                                                                                            
                                                                                                                                                                            
kern.random.sys.harvest.ethernet=0   #                                                                                                                                      
kern.random.sys.harvest.point_to_point=0 #                                                                                                                                  
kern.random.sys.harvest.interrupt=0   #                                                                                                                                     
kern.random.sys.harvest.swi=0      #                                                                                                                                        
                                                                                                                                                                            
net.inet.icmp.drop_redirect=1                                                                                                                                               
net.inet.ip.fastforwarding=1                    