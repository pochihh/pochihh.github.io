---
title: "Automatic Thermometer System with Smart Access Control"
excerpt: "I led a student volunteer team that built 80 automatic temperature screening stations for 34,000 students and faculty at National Taiwan University.<br/><img src='/images/ntu-thermometer.png' loading='lazy' alt='Automatic forehead thermometer with an integrated card reader'>"
collection: projects
---

**Student Volunteer Team Lead · National Taiwan University · Taipei, Taiwan · June 2020**

During COVID-19, staff at National Taiwan University (NTU) had to stand close to each person to take their temperature. I led a student team that adapted an existing NTU thermometer so people could check their own temperature and log their entry at one station.

NTU asked us to build **80 stations** for **34,000 students and faculty**.

![The forehead sensor mounted above the access control unit](/images/ntu-thermometer.png)

## One temperature check per day

We worked with the NTU Computer Center to connect the thermometer to the campus access control system. I designed the electronics and PCB layout and wrote the ESP32 firmware in C.

1. Students and staff tapped their campus ID on the NFC reader or scanned an ID barcode.
2. On their first visit of the day, they brought their forehead near the sensor. A proximity switch triggered the measurement, and the ESP32 sent the reading to the campus database over Wi-Fi.
3. The device communicated with the entrance computer over Bluetooth to log the visit. On subsequent visits that day, people only needed to scan their ID.

Our work earned nominations for the Altruistic Award and the Social Devotion Special Award.

[Watch the demonstration](https://youtu.be/-5XMCsRwII0) · [View the source code and hardware documentation on GitHub](https://github.com/pochihh/Automatic-Forehead-Thermometer)
