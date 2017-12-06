* [setrootpass](https://github.com/m4rcu5nl/ansible-role-common/wiki/examples#setrootpass)
## setrootpass
By default this variable is not set. The 2 use cases I personally use this for is for deploying new servers and periodically change server root passwords. This is how I approach each case...

### Deploy new hosts
By far the most straight forward way is to set the variable directly in your ansible-playbook command. Lets assume you call this role in a playbook called bootstrap.yml and you have a host group called 'new-hosts' in your inventory, your ansible-playbook command would look something like this:
```
ansible-playbook -i path/to/inventory new-hosts bootstrap.yml -e setrootpass=True
```
### Periodic root password change
For this purpose I tagged tasks 'setrootpass'. So to just update the root password for every host in your inventory without running the entire role you can do the following:
```
ansible-playbook -i path/to/inventory all bootstrap.yml -e setrootpass=True --tags setrootpass
```