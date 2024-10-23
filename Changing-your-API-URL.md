If you're setting up UptimeMatrix for the first time and you're using UptimeMatrix Core (UptimeMatrix as SaaS) you should see an API URL upon logging into the [dashboard](https://app.uptimematrix.com)
![Screenshot 2024-10-23 at 1 35 11 PM](https://github.com/user-attachments/assets/72e3ab22-e3c5-4a88-975e-2e9b44bebad8)


> [!NOTE]
> UptimeMatrix/Core is still in development, the UI and this wiki may change often.


Once you have got your API URL, in our case "https://app.uptimematrix.com/pubdat/demo.json" you will need to edit the ``script.js`` file in your [Spark](https://github.com/layeredy/uptimematrix-statuspage-spark) or [Pulse](https://github.com/layeredy/uptimematrix-statuspage-pulse) powered website.

![uptimematrix-2024-oct23](https://github.com/user-attachments/assets/bd80d75c-fed4-4566-bb60-8fcac186e516)

You need to set the "data.json" (default value) to whatever your API URL is, in this demo; ours should look like this (see below screenshot)
![2024-10-23_13-42](https://github.com/user-attachments/assets/4850783d-4020-4583-a217-d87001e881b3)


