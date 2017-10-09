
# PC setup

On the remote PC where you want to stream images, run the following command:
```
sudo iptables -t nat -A PREROUTING -p tcp --dport 21 -j REDIRECT --to-ports 2121
```


# Cameras setup
