On the Pi:

Install git.

`sudo apt-get install git`

Clone the repo to /home/pi:

`git clone https://github.com/tmkdev/picanbus_mon.git`

Install the packages in [packages.doc](../blob/master/packages.doc) and cantools from pypi

`cd picanbus_mon`  
`sudo apt-get install $(cat packages.doc)`  
`sudo pip3 install cantools`  