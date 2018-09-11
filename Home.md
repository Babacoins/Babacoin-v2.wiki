1.first download babacoin-Qt for [Windows](https://raw.githubusercontent.com/Babacoins/Babacoin-v2/master/windows-qt.zip)   

![](https://github.com/Babacoins/Babacoin-v2/blob/master/doc/img/sshot-1.png)


2.you need 2501 babacoin 2500 for colateral masternode and 1 babacoin for transaksion fee maybe less than that

![](https://github.com/Babacoins/Babacoin-v2/blob/master/doc/img/sshot-2.png)


3.go to receive then name the label exsample: 
  label: mn1 ,amount: 2500 (minimal masternode colateral), then click request payment 
![](https://github.com/Babacoins/Babacoin-v2/blob/master/doc/img/sshot-3.png)


4.then copy address like this 
 ![](https://github.com/Babacoins/Babacoin-v2/blob/master/doc/img/sshot-4.png)


5. got to send then paste the address you copy before in step 4, then paste in pay to ,amount 2500 then click send 
 ![](https://github.com/Babacoins/Babacoin-v2/blob/master/doc/img/sshot-5.png)


6.when top up dialog come then click yes
 ![](https://github.com/Babacoins/Babacoin-v2/blob/master/doc/img/sshot-6.png)


7.go to tool chose debug console then type masternode genkey 
 ![](https://github.com/Babacoins/Babacoin-v2/blob/master/doc/img/sshot-7.png)
 in this step you need copy this masternode privayte key in to notepad to make easy to copy and paste
 exs: 2a2awUqgSXskdDznDfvCYb9FxhMwnmYcicsb5gkjLmHHbuQQteb


8.still in the console then type masternode outputs 
  ![](https://github.com/Babacoins/Babacoin-v2/blob/master/doc/img/sshot-8.png)
  in this step, masternode outputs there is 2 output 
  exs:345bf622c11413ca211e647406b1c99d89ea1f51b669632b717af843311db49b and 0


9.go to tools then chose open masternode configuration file
  ![](https://github.com/Babacoins/Babacoin-v2/blob/master/doc/img/sshot-9.png)
  mn1 127.0.0.1:8888 2a2awUqgSXskdDznDfvCYb9FxhMwnmYcicsb5gkjLmHHbuQQteb --> (from step 7) 345bf622c11413ca211e647406b1c99d89ea1f51b669632b717af843311db49b --> (from step 8 ) and 0 --> (from step 8)


10.overall will be like this : 
mn1 127.0.0.1:8888 2a2awUqgSXskdDznDfvCYb9FxhMwnmYcicsb5gkjLmHHbuQQteb 345bf622c11413ca211e647406b1c99d89ea1f51b669632b717af843311db49b 0

![](https://github.com/Babacoins/Babacoin-v2/blob/master/doc/img/sshot-10.png)


11. go to tools the chose open wallet configuration file then file like this
![](https://github.com/Babacoins/Babacoin-v2/blob/master/doc/img/sshot-11.png)

rpcuser=babacoinrp1c163x      <--- random and unix username charater and number only

rpcpassword=baba1password163x <--- random and unix password charater and number only

rpcallowip=127.0.0.1

listen=1

server=1

daemon=1

txindex=1

logtimestamps=1

maxconnections=256

masternode=1

port=8888

addnode=46.19.33.163

addnode=46.19.34.263

addnode=155.94.175.76

addnode=155.94.175.72

masternodeaddr=127.0.0.1:8888

masternodeprivkey=2a2awUqgSXskdDznDfvCYb9FxhMwnmYcicsb5gkjLmHHbuQQteb   <--- this is masternode private key in step 7 

![](https://github.com/Babacoins/Babacoin-v2/blob/master/doc/img/sshot-12.png)


12.close windows qt then reopen windows qt then go to masternode you will find like this in there 
 ![](https://github.com/Babacoins/Babacoin-v2/blob/master/doc/img/sshot-13.png)
 then click start alias your masternode now active



13.wait for a while around 10 minute to 1 hour maybe more if you get interest like this 
 ![](https://github.com/Babacoins/Babacoin-v2/blob/master/doc/img/sshot-14.png) 
your masternode already active and get paid



14.  congratulation you did it...
