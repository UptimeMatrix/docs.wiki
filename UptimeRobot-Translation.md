# Translation layer for UptimeRobot to work with UptimeMatrix
UptimeMatrix integrates with UptimeRobot via their API. 

Explanation for translation:
![translation](https://github.com/user-attachments/assets/4c113a79-6df0-4611-afe2-b547b088c8d7)

## Features:
- Whitelabel status-page
- Integrates with all UptimeMatrix-compatible themes
- Categories (See the usage section for usage)

## Requirements:
- An [UptimeRobot](https://uptimerobot.com/) account with an API key
- A working server running the translator and/or UptimeMatrix compatible status-page

## Usage:
Run the Download and run the Python file [here](https://github.com/layeredy/uptimematrix-translators/releases/tag/uptimerobot-latest) and setup a cronjob if you want automatic updating instead of simply importing

How to use categories:
> [!NOTE]
> All your services will be in a generic category if they do not have a category tag added in UptimeRobot.

Your service in UptimeRobot should look like this: 

![category-usage-example](https://github.com/user-attachments/assets/dce28b9a-a6d6-4ce3-878b-f435a9f889d4)

Which will translate into this JSON:

![image](https://github.com/user-attachments/assets/2cc813b8-8c1e-4d66-a1d9-aa138aca92dc)

And this output from the status-page:

![image](https://github.com/user-attachments/assets/d2c1a1bd-a0b0-4735-9099-7465bf5c9f7d)

--

Any ungrouped services will show up in the "Ungrouped" category and will look like this:

![image](https://github.com/user-attachments/assets/6bd99761-c576-4a35-9f2c-5c7f358200b7)

*Demos including a status-page are using [Spark version 1.0.5](https://github.com/layeredy/uptimematrix-statuspage-spark/releases/tag/1.0.5)*

## Setup:
See setup.md file at [layeredy/uptimematrix-translators](https://github.com/layeredy/uptimematrix-translators)

> [!WARNING]
> Translation for UptimeMatrix **will not** work with the [dashboard](https://app.upptimematrix.com), you will not be able to modify your status-page manually
