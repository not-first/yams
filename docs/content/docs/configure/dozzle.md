---
weight: 10
title: Dozzle
---

Installation is complete! Good job. However, this was the easiest step. You still have all the containers and services to configure. Don't worry though, we will walk you through it step by step! The first service we will configure is Dozzle.

---

# Dozzle

### What is Dozzle?

> [!INFO]
> If you are unsure what Docker is, or how it works, please read the [Docker Fundamentals](/docs/fundamentals/docker-and-compose/) page first.

Dozzle is a simple log viewer for Docker containers. It allows you to view the logs of your containers in real time, which is very useful for troubleshooting and monitoring your applications. It also providers the ability to perform simple actions on containers such as stop, start, update, and even run commands inside them! It will help us verify that everything is working as we go along, and allow us to spot any errors that might occur.

*Check out Dozzle's Github [here](https://github.com/amir20/dozzle) and the documentation [here](https://dozzle.dev/guide/getting-started).*

## Configuring Dozzle

## Set up Process

Open up your Dozzle interface by using this link: [http://_USER_IP_:8777](http://_USER_IP_:8777)

You will see an account creation screen.

{{< image src="/pics/dozzle/dozzle-1.png" alt="Dozzle login screen" title="" loading="auto" >}}

> [!TIP]
> Click on images throughout the guide to temporarily make them bigger. Click again to make them small again.

Create a new account (don't worry, this is just on your local system) with a username and password, then click 'Create account'. Remember to save your credentials somewhere. You can continue without an account but this will allow anybody on your network to control and access your containers! Not fun.

{{< image src="/pics/dozzle/dozzle-2.png" alt="Main Dozzle interface screenshot" title="" loading="auto" >}}


After Dozzle automatically restarts you will be brought to a sign in screen. Enter in your new Dozzle username and password

{{< image src="/pics/dozzle/dozzle-3.png" alt="Main Dozzle interface screenshot" title="" loading="auto" >}}


Once you are in it will automatically place you back in the onboarding process. Here, you can configure what you will have access to do within Dozzle. The two options are:
- **Start, stop and restart**: Allows you to perform these basic container control actions on any running containers. This is very useful, and can be handy to keep switched on!
- **Shell**: Allows you to run commands within a shell session inside your containers. This *can* be very helpful in some situations but, as warned below, can be a security risk if anyone gets control of your Dozzle interface! It is safer to leave this off, unless you know what you are doing.

{{< image src="/pics/dozzle/dozzle-4.png" alt="Main Dozzle interface screenshot" title="" loading="auto" >}}

Next, Dozzle will advertise its online cloud service. No thanks! Click 'Not now'.

{{< image src="/pics/dozzle/dozzle-5.png" alt="Main Dozzle interface screenshot" title="" loading="auto" >}}

Dozzle has the ability to monitor containers and resource usage across multiple hosts. This can be extremely helpful if you plan to run containers across multiple machines, and want to keep on eye on them from one place. However, YAMS runs all its containers on a singular machine, so we won't be needing this for now. Click 'Not now'.

{{< image src="/pics/dozzle/dozzle-6.png" alt="Main Dozzle interface screenshot" title="" loading="auto" >}}

**This next section is up to you.**

Dozzle allows you to update containers through its interface. It can either only exclusively allow you to do this manually, or conduct automatic updates to select/all your containers on a schedule. It is your decision on what you want to do.

It is important to keep containers up to date to avoid security risks and to take advantage of new features, but if a service publishes a release with a breaking change an automatic update might break a few things in your setup.

Generally:
- If you want to stay on the safer side, don't allow automatic updates. Conduct updates manually after reviewing release notes for service.
- If you want to stay on the convenient side, allow automatic updates selectively by enabling the 'Update Automatically' switch and selecting the 'Labelled containers' radio button. Then, at some point in the future, add the `dev.dozzle.update=auto` label into your docker compose for any containers you want to automatically update. Do this for stable services which rarely have breaking changes (e.g Radarr, Sonarr), but keep vital services (e.g Gluetun, Jellyfin) without the label, and you can update these manual.

{{< image src="/pics/dozzle/dozzle-7.png" alt="Main Dozzle interface screenshot" title="" loading="auto" >}}

Done! Now, click 'Restart Dozzle' and we are ready to start learning how it works.


### Using Dozzle
Now, Dozzle is a very simple utility. That's a big part of the reason why it is so great. This is what it looks like (at least of the time of writing 😅):

{{< image src="/pics/dozzle/dozzle-8.png" alt="Dozzle container view screenshot" title="" loading="auto" >}}


On the left you will see all the docker containers that are running.

If you don't have any container selected, you will see a nice overview screen! Dozzle will display how much of your server's CPU and RAM is being used in total, and by all of your running applications just below. However, it is more useful to actually use it for its main purpose: viewing logs. Click on the 'radarr' container in the sidebar.

{{< image src="/pics/dozzle/dozzle-9.png" alt="Dozzle container view screenshot" title="" loading="auto" >}}


And wow, look at that! All of the internal logs from Radarr being handily presented straight to you. You can scroll through them, filter them and even search them! This is the ***first*** place you want to look when anything goes wrong with an application because it is where it logs its activity!
*Remember, Dozzle is just a viewer for the Docker container logs. If Dozzle is down, you can still view container logs using the standard `docker logs` commands.*

If you click the three dots in the top right, you get all your handy container actions. Here you can Start, Stop, Restart, Update or even inspect a container to see its volumes, networks and more.

> [!TIP]
> Dozzle only shows running container by default! If you want to see stopped ones too, click the three dots at the top left of the sidebar and select 'Show All Containers'.

And there it is! If you ever need to emergency stop or restart a container from your phone, that is how you can do it.

---

Done. Main point: Dozzle is how you check on your containers.

Mostly their logs, but also if they are actually running, and to see their resource usage. Remember this as your progress throughout the guide.

**Next up: qBitTorrent.**