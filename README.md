![Wayne Francis (@ExceedLimitations). A calico cat watches a smart feeder dispense food on a pixel-art electronics bench.](./workbench.png)

# Hey, I’m Wayne 👋

I build web apps that connect to hardware in Iligan City, Philippines. Sometimes that means turning a sensor reading into a chart. Sometimes it means getting the right amount of kibble into a bowl.

## 🐾 On my workbench

**[PawCare](https://github.com/ExceedLimitations/PawCare) · Smart pet feeder**  
Pick a portion in the React dashboard and an ESP32 opens the hopper. A load cell measures how much food reaches the bowl. You can also schedule meals and see when each portion was dispensed.

**[OptiFeed](https://github.com/ExceedLimitations/Optifeed) · Pellet measurement**  
View sensor readings, explore measurement charts, and open reports in the browser. A Node.js backend connects the dashboard to PostgreSQL.

## 🧰 Tools I use

![Six tools from my projects: JavaScript, React, Node.js, ESP32, MQTT, and PostgreSQL.](./toolbox.svg)

In PawCare, the ESP32 sends food-level readings over MQTT. The server passes them to the dashboard through Socket.IO, so the gauge updates while you watch.

[Browse my repositories →](https://github.com/ExceedLimitations?tab=repositories)