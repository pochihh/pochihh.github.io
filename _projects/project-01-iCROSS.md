---
title: "Infant Cardiac Robotic System (iCROSS)"
excerpt: "I designed two robotic arms to work side by side in the tight space available during infant heart surgery.<br/><img src='https://i.imgur.com/5fWK4lw.png'>"
collection: projects
---
![The iCROSS dual-arm surgical robot](/images/icross.png)

For infant heart surgery, two instruments need to reach the same small area without the robotic arms getting in each other’s way. I developed the kinematic design for **iCROSS**, built the mechanisms, and integrated the mechanical and electronic systems.

The robot has **14 degrees of freedom**. The operator controls each arm remotely with a six-degree-of-freedom joystick. Two linear joints let the arms move close together.

![](/images/iCROSS%20mechanism.png)

Here’s how the joints connect to position each instrument.

![](/images/iCROSS%20KN.png)

I arranged the joints to keep the arms compact while giving each instrument room to move.

![](/images/iCROSS%20J5.png)


## Prototype development

I tested the range of motion of a single joint on the bench before integrating the arms into the full system.

<img src="/images/icross-joint.gif" loading="lazy" alt="A blue prototype joint sweeping back and forth on a test stand">

The handheld prototype shows how the links move together as the arm folds and extends.

<img src="/images/icross-prototype.gif" loading="lazy" alt="A handheld arm prototype bending and extending over a workbench">

![Motor and transmission assemblies on the workbench](/images/icross-modules.png)

![The two arms mounted in the iCROSS frame during assembly](/images/icross-assembly.png)

## Two arms working together

In this dissection test, both instruments work side by side in the same small area.

<iframe width="560" height="315" src="https://www.youtube.com/embed/hgtGZ7Wn6YA?si=cH_IWDpUB8v_3bUy" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

## Testing a surgical task

One procedure we designed iCROSS for was patent ductus arteriosus (PDA) closure, which involves closing a blood vessel near the heart. In our remote control experiments, we completed the ligation task in **one minute or less**.

We published the design and experimental results in [our IROS 2022 paper](/publication/2022-10-23_iCROSS).

<iframe width="560" height="315" src="https://www.youtube.com/embed/RACPwt9ZMvE?si=fc6wvT4eEBkkWHOd" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
