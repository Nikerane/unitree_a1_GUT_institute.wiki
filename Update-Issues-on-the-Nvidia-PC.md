Remove the old key 
```
sudo apt-key del F42ED6FBAB17C654`
```
Add the ROS GPG key again:
Use  to fetch and add the key from a key server.apt-key adv
```
sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys F42ED6FBAB17C654
```
Update your package lists
```
sudo apt update
```