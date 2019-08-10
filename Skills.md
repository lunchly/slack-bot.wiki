Skills are self-contained plugins used to extend Lunchly's features. Skills expose the Lunchly app state along with the Slack RTM and Web clients, allowing you to write new skills that can interact with Slack messages and also with the Lunchly app state. 

Skills can utilize Listeners to subscribe to specific events. Listeners utilize the RTM client to watch for specific events and can respond to important events using Actions.

![Lunchly skills, listeners, and actions](https://user-images.githubusercontent.com/1934719/62827219-b6957680-bb7f-11e9-9707-094edbfb59a5.png)