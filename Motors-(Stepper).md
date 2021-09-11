# Stepper motors

For the VzBot project, when using stepper motors, NEMA 17 steppers are recommended. The aim is to find the balance between top speed and top torque (the two are often mutually exclusive). 

## Recommended steppers

| Manufacturer  | Model Number | Size | Deg. | Ind. | Amp. | Res. | Link |
| ------------- | ------------ | ---- | ---- | ---- | ---- | ---- | ---- |
| LDO           | LDO-42STH47-2504AC | 47mm | 1.8° | 2.5A | 1.8mH | 1.25Ω | https://www.ratrig.com/hardware2/electronics/nema-17-stepper-motor.html |
| Wentai        | 42BYGHW811         | 48mm | 1.8° | 2.5A | 1.8mH | 1.25Ω | https://www.aliexpress.com/store/603041/search?SearchText=42BYGHW811 |
| E3D           | High Torque        | 48mm | 0.9° | 2.8A | 2.8mH | 1.65Ω | https://e3d-online.com/products/motors |

## Stepper voltage and different motors

Here you can see the theoretical achievable speeds for different motors running at 48V.

[![IMAGE ALT TEXT HERE](https://cdn.discordapp.com/attachments/831197784510169178/881810388419747870/Screen_Shot_2021-08-24_at_9.57.13_AM.png)](https://cdn.discordapp.com/attachments/831197784510169178/881810388419747870/Screen_Shot_2021-08-24_at_9.57.13_AM.png)

Supplying your stepper drivers with a higher voltage allows them to maintain their torque for higher speeds. Higher torque equals higher acceleration.

![](https://cdn.discordapp.com/attachments/789942382388183080/875055836907585546/2021-08-11-183924_1248x490_scrot.png)

Going from 24V to 48V shifts the point from which the torque drops off to the right. Changing from 24V to 48V would allow you to maintain the acceleration and go double the speed.

![](https://cdn.discordapp.com/attachments/789942382388183080/875056690280665198/2021-08-11-184248_1251x507_scrot.png)

![](https://discord.com/channels/641407187004030997/789942382388183080/875056692407173170)

## Videos 

<!--
Use: [![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/YOUTUBE_VIDEO_ID_HERE/0.jpg)](https://www.youtube.com/watch?v=YOUTUBE_VIDEO_ID_HERE)
-->

### How fast can your printer go by EddieTheEngineer

[![Eddie the engineer "How fast can your printer go"](https://www.youtube.com/watch?v=lftsMrksdTA/0.jpg)](https://www.youtube.com/watch?v=lftsMrksdTA)


### E3D High Torque vs LDO 60mm by Vez

[![E3D High Torque vs LDO 60mm by Vez](https://img.youtube.com/vi/5p1n0G8H4cE/0.jpg)](https://www.youtube.com/watch?v=5p1n0G8H4cE)

