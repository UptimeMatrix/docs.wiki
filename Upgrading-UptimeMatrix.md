> [!NOTE]
> This guide assumes you have a basic knowledge of Linux and server management, if you do not; we recommend using a shared host, we will also be adding a "hosted-by" version of UptimeMatrix in the future where you will need no server, just a domain and a CNAME record.

First, Backup your entire UptimeMatrix directory 
To do this, switch to your webserver's directory, for this guide we will be using ``/var/www/html/`` and then make a new directory in a different area, we will be using ``/uptimematrix-backup/`` for this demo.

Run ``mv /var/www/html/* /uptimematrix-backup/`` (make sure you replace ``/var/www/html`` and ``/uptimematrix-backup`` with the directories you are using.)
![12024-10-23_14-12](https://github.com/user-attachments/assets/46c7e11e-c479-4a0d-859c-0ca47dae3fd6)

Then, run ``git clone https://github.com/layeredy/uptimematrix-statuspage-spark.git .`` or ``git clone https://github.com/layeredy/uptimematrix-statuspage-pulse.git .`` (depending on which theme you want to use). 
![2](https://github.com/user-attachments/assets/92291a44-60b2-4536-8371-c4f06ac59511)

Now, you are running the latest version of UptimeMatrix Spark or Pulse. You can double check this by verifying that the version seen in the source for index.html matches the latest release of UptimeMatrix Spark or Pulse. 

![ver](https://github.com/user-attachments/assets/bd3692b5-77c3-4928-a2f7-5787011cb258)

![ghver](https://github.com/user-attachments/assets/6d520be2-ce35-432b-aed3-e27e9f0a1ff4)


Finally, you can edit your ``script.js`` file to use the correct API URL (See [Changing your API URL](https://github.com/uptimematrix/docs/wiki/Changing-your-API-URL))

![scriptjs](https://github.com/user-attachments/assets/f1bc9fd2-6cb3-4a48-a43b-e7acc2249da8)


> [!NOTE]
> If you have made any CSS modifications to UptimeMatrix, make sure you grab them from your backup and check for conflicts after updating.



