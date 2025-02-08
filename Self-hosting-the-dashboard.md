# Self-hosting the UptimeMatrix dashboard

> [!NOTE]
> This guide uses Ubuntu

**You should use root or sudo for this guide, prefix your commands with ``sudo`` for sudo or use ``sudo su root`` to switch to root.**

1. Setup your VM/VPS by SSHing into it
2. Install NGINX with ``sudo apt install nginx -y``
![image](https://github.com/user-attachments/assets/938864bf-cac4-4618-b140-74b78869039a)

3. Create a new directory with ``mkdir /var/www/um-dash`` and move to it with ``cd /var/www/um-dash``
![image](https://github.com/user-attachments/assets/c6014b4f-457e-4136-a8de-7a35de280fda)

4. Clone the repository using ``git clone https://github.com/UptimeMatrix/dashboard .`` 

![image](https://github.com/user-attachments/assets/13e7b85b-2db9-4e52-b286-62f6aaa0527c)

5. Setup a Python venv using ``python3 -m venv dash``

6. Activate your venv using ``source dash/bin/activate``
*Note: You may need to install venv, use ``sudo apt install python3.12-venv`` to do this.*
![image](https://github.com/user-attachments/assets/87a05938-bac7-4e5b-88ae-de1b6a80b063)

7. Run ``pip install -r requirements.txt``

8. Run ``python3 main.py`` and make sure there are no errors.

9. Hit CTRL+C to exit the script.

10. Remove the default NGINX config by ``rm /etc/nginx/sites-enabled/default``

11. Create the UptimeMatrix NGINX config by running ``sudo curl -o /etc/nginx/sites-enabled/uptimematrix https://gist.githubusercontent.com/imlayered/c5b3d4a27ac23368b17e2652a0d504a3/raw/5ae5670d66b58b01dfc9bfa3c6fad85d3a920cd1/uptimematrix`` 

12. Restart the NGINX service by running ``sudo systemctl restart nginx`` 

13. Install the UptimeMatrix service by running ``sudo curl https://gist.githubusercontent.com/imlayered/2a0b906a55b8bcc8ebb1d75dc804255f/raw/c6138bc031c46adeefc1fafbbe851899ee406247/uptimematrix-dashboard.service -o /etc/systemd/system/uptimematrix-dashboard.service`` 

14. Reload systemctl using ``sudo systemctl daemon-reload`` 

15. Enable and start the service using ``sudo systemctl enable uptimematrix-dashboard && sudo systemctl start uptimematrix-dashboard``

16. Change your login by running ``nano /var/www/um-dash/users.yml``.

You should now have the dashboard running and you can use (URL)/data as your API URL in UptimeMatrix