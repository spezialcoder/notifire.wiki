Welcome to the notifire wiki!

**How do i install notifire**
----------------------------------------------------------------
First, create a new user with "python nadduser.py <name> <role> <password>" For Role, enter "admin.role" for an admin right for "user.role"
Note: With "python nadduser.py --delete <user>" you can delete users

Now configure notifire.conf
An example

#Configuration of notifire
port = <port to connect>
#denied_user = ["user1", "user2"]
denied_user = <Forbidden users (for none please enter "None">
server_name = <your name for the server>
listen = <How many people connect>
ip = <ip from server>

Now you still have to configure the client. When creating a new user, the secret will be output at the end. You have to copy this (without "Secret:") and insert an example into the client configuration

#Configuration of notifire
port = <port to connect>
ip = <ip to connect>
secret = 4d4152436e6a4a656b5551587463504d7959766e47587854656159567444

Now you can start notifire with "python notifire.py"

**Working with notifire**
-----------------------------------------------------------------
Once you've configured and installed everything, you can connect a PC on the same network to notifire with the command "python notifire_client.py".

NOTE: You must execute the command in the folder where notifire_client.py is. Standart in the folder client

To send notifications, enter "python notifire_client.py --session". Confirm password and user (user must be admin) .To send, enter "send <message>". To close the session, type "exit "