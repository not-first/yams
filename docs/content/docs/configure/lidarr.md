---
weight: 50
title: Lidarr
---

# What is Lidarr?

> [!INFO]
> Remember that Lidarr was optional to enable in the installer. If you didn't enable it, feel free to *skip this section and process to the [Chaptarr configuration](/docs/configure/chaptarr).*

Lidarr is an application that controls behind-the-scenes processes related to **music**. It will do many helpful things in our media server:
- Search for music we have added across our indexers to find available torrents and Usenet files
- Rank these based information such as file size, quality, number of seeders, etc
- Send the best match to the downloader (qBitTorrent for torrents, SABnzbd for Usenet)
- After the download is done, hardlink the file into an organised folder on disk for our streaming application to read from

In short, Lidarr is going to manage all our movies: find them, pick sort them, and keep everything organized on disk.

Check out their website [here](https://lidarr.audio/).


## Initial configuration

In your browser, go to [http://_USER_IP_:8686/](http://_USER_IP_:8686/).

- Select "Forms (Login Page)" as the "Authentication Method"
- Optionally, in "Authentication Required" select "Disabled for Local Addresses" (this means you won't need to login when you're at home - but neither will any other device on your network!)
- Fill a username and password to use as your new personal account
- Set 'Allowed Hosts' to the hostname of any URL addresses you will use to access Lidarr. For now, since you are using the URL `http://_USER_IP_:7878/` the setting should just be set to this: `localhost, _USER_IP_, lidarr`. `localhost` allows sources from the local machine, and `lidarr` allows any other containers within YAMS to address it directly through the Docker network.

{{< image src="/pics/lidarr/lidarr-1.png" alt="" title="" loading="auto" >}}

### Media management

First, go to "Settings" and then "Media management". On this screen, click on the big ➕ sign.

{{< image src="/pics/lidarr/lidarr-2.png" alt="" title="" loading="auto" >}}

On the "Add root folder" modal, add the following information:

- On "Name", set it to `Music`
- On "Path", set it to `/data/music/`

Finally, click on "Save".

{{< image src="/pics/lidarr/lidarr-3.png" alt="" title="" loading="auto" >}}


### Download Clients

Here, you'll add the download clients for Lidarr. That's where you'll tie in Lidarr with [qBittorrent](/docs/configure/qbittorrent).

In "Settings", go to "Download Clients" and click on the ➕ button.

{{< image src="/pics/lidarr/lidarr-4.png" alt="" title="" loading="auto" >}}

On the "Add Download Client" screen, scroll down and click on "qBittorrent".

{{< image src="/pics/radarr/radarr-6.png" alt="" title="" loading="auto" >}}

Fill in these details:
- Name: qBittorrent (or whatever you want to call it!)
- Host: `gluetun` (since it is running masked *behind* the Gluetun VPN container)
- Port: 8081
- API Key: Your qBitTorrent API key [you generated earlier](/docs/configure/qbittorrent/#generating-an-api-key). It is probably in your `_INSTALL_PATH_/.env`, you could copy it over from there.
- All other settings can stay the same.

{{< image src="/pics/lidarr/lidarr-5.png" alt="" title="" loading="auto" >}}

At the bottom, you can click on "Test" and if everything is OK you should see a ✅
{{< image src="/pics/radarr/radarr-8.png" alt="" title="" loading="auto" >}}
{{< image src="/pics/radarr/radarr-9.png" alt="" title="" loading="auto" >}}

If everything is fine, click on "Save". You should see your download client added to the "Download Clients" page now!

{{< image src="/pics/lidarr/lidarr-6.png" alt="" title="" loading="auto" >}}

All done.

---

## Moving forward!

Perfect. Next is Chaptarr. Another optional piece of software, this one for managing books! You are going well, stay strong.