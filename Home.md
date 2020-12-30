Welcome to the homebridge-http-webhooks-countdown wiki! Why is this here?

I was looking for a way to set a dynamic timer to use as a trigger for HomeKit Home Automations. I couldn't find one, so when I found homebridge-http-webhooks, I modified it so that it would decrement the value of a lightbulb or light sensor by one every minute until it turns off (lightbulb) or reaches 0 (light sensor).

I could then use that as the trigger for a Home Automation. And here we are.