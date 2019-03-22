This section of the wiki is intended for TEV Users. A separate section of the wiki is dedicated to [potential] TEV Developers.

Using the application follows a few steps, each of which is described in more detail here.

1. Download and install a JRE (if necessary)
1. Export the Tumblr Blog, and download the `ZIP`
1. Download the TEV application (`JAR` file)
1. Import the content into the application
1. Use TEV

Each of these is described below.

# Download and install a Java Runtime Environment

Technically, this doesn't need to be the first step. However, since *some* technical know-how is required to run TEV (unfortunately), this is a good place to start, since the users who cannot complete this step won't be able to use the application anyway.

This step may not be required; to find out, check what version of Java is installed. Open a command prompt, and type the following:

```
java -version
```

If Java is already installed, a message similar to the following should be shown:

```
C:\Users\username>java -version
java version "1.8.0_201"
Java(TM) SE Runtime Environment (build 1.8.0_201-b09)
Java HotSpot(TM) 64-bit Server VM (build 25.201-b09, mixed mode)
```

The exact build of the JRE isn't important, as long as the version number is 1.8 or higher.

If Java isn't installed, or if the version is less than 1.8, it can be downloaded from [Oracle's website](https://www.java.com/en/download/).

Where possible, choose the **64-bit** or **32-bit** version of Java according to your machine; i.e. 64-bit Java should be installed on 64-bit Windows.

# Export the Tumblr Blog

Tumblr provides a facility for exporting a user's content, including blog posts and conversations from their messaging system. It only works from their website, not any of the mobile versions of the site.

Take the following steps:

1. Open Tumblr on a web browser, and log in if necessary
1. Go to the **Settings** page: Click the icon of a person in the top right-hand corner of the page; Choose the Settings menu; Along the right side of the page there will be various options (**Account**, **Dashboard**, **Notifications**, ...), along with a list of one or more blogs (depending how many the user has created); click the blog to be exported.
1. At the bottom of the settings page for the blog will be a button to **Export** the blog; click it.
1. Tumblr will begin the process of exporting the content. This will take time; in Dec of 2018, when there was a max exodus from Tumblr, this process was often taking multiple _days_, though it should be quicker than that now that things have died down a bit.
1. When the export is complete (Tumblr will send a notification to the registered email address), a new button will appear at the bottom of the same settings page for downloading the blog. Click it to download the export, which will be a big `ZIP` file.

Once the ZIP file is downloaded, it can be extracted onto your local machine. 

## Extracting the ZIP

The file downloaded will have a long file name, with a random set of numbers and letters, before the `.zip` extension. Depending on the size of the blog downloaded it can be very large, but any program that works with ZIP files should work for unzipping the downloaded file. 

Windows 10's out of the box capabilities for working with ZIP files don't seem to work, however. For users who are on bare-bones installations of Windows 10, without any ZIP-related programs installed, the file can be unzipped using **PowerShell**. Open a PowerShell window, navigate to the directory containing the ZIP file, and enter the following:

```
Expand-Archive <long-file-name>.zip
```

This will create a sub-folder with the same name as the ZIP file (the long series of letters and numbers), into which will be extracted three files:

* a `media` folder
* a `messages.xml` file
* a `posts.zip` file

Use the same procedure to unzip the `posts.zip` file.

Once the ZIP(s) are extracted, the following structure will exist:

```
<long folder name of letters and numbers>/
├── messages.xml
├── posts.zip
├── media/
│   └── images and videos are located here
├── posts/
│   └── posts.xml
└── html/
    └── html versions of posts
```

To finish cleaning everything up, the `posts.zip` file can be deleted, and the long folder name can be renamed to something more manageable.

## Exploring the Contents

The images and videos in the `media` folder are named according to the ID post within within which they appear; for example, for a video post #123 there will be a file named `123.mp4`. Images, for some reason, are all duplicated, so a photo post #123 with two JPG images will have `123_0.jpg`, `123_1.jpg`, `123_2.jpg`, and `123_3.jpg`. The images `123_0.jpg` and `123_2.jpg` will be duplicates of each other, as are `123_1.jpg` and `123_3.jpg`. Same size and dimensions, same colour depths; they're just duplicates.

The HTML documents in the `html` folder are also named according to the post number, so post #123 will have a file named 123.html. These files are ignored by TEV. They also make no reference to the images/videos in the `media` folder, but instead reference the files as they're stored on Tumblr's servers.

# Download the TEV application

With the export downloaded from Tumblr, the TEV application can be downloaded. Navigate to the [TEV Releases page](https://github.com/tiyb/tev/releases) and download the `JAR` file for the desired version of the application. (You can also go directly to the [latest release](https://github.com/tiyb/tev/releases/latest) page, which is usually the desired version.)

Download the `JAR` file anywhere on the local computer; the specific location doesn't matter, *except* that it will be creating a small data store of all of the information it gathers about the blog, so it might be a good idea to download it to a drive with enough disk space to run.

**Depending on the version of the virus scanner being used, this download might take a long time -- or *seem* to take a long time -- because it takes a while for some virus scanning applications to scan the entire `JAR` file.**

## Run the application

Once the application has been downloaded, it can be run. Open a command prompt, and navigate to the directory where the `JAR` was downloaded, and then run the following:

```
java -jar <jarname>.jar
```

For example, if the file downloaded was named `tev-v2.0.0-alpha.jar`, then the following command would be executed:

```
java -jar tev-v2.0.0-alpha.jar
```

This will start the underlying **Spring Boot** technology, and a number of messages will scroll by, until a message that looks similar to the following appears:

```
Started TevApplication in 1.322 seconds (JVM running for 2380.857)
```

The actual amount of time will vary, but the message will be similar to this. *Do not* close the command prompt at this point, as it needs to continue running.

Once this message has appeared, open a web browser (any *should* do, though Firefox seems to have issues with media; Chrome is recommended), and navigate to `http://localhost:8080`, which should present a page, indicating that there are no posts yet.

## Stop the application

When you're done working with the application, go back to the command prompt and press *Ctrl+c* to stop it. A couple of additional messages will appear, similar to the following, and then the application will be shut down:

```
HikariPool-3 - Shutdown initiated...
HikariPool-3 - Shutdown completed.
```

Data saved by the application will be retained; when it is restarted (by executing the `java -jar ...` command above), the data will still be there.

# Import the content into the application

Now that the application is up and running, Tumblr content can be imported into the application. Go to the **Settings** page (via the menu in the application's header). There are a few pieces here to fill in:

## Post View Settings

These settings control how posts are viewed.

* **Base Media Path**: This setting controls where the application can find media (images and videos) when displaying posts. Set it to the path where the images are stored on the local computer; e.g. `C:\Users\<username>\Documents\tumblr\tumblr\media` or something similar. Without this setting, images/videos won't show in certain posts.
* **Filter On**: Indicates whether posts should be filtered on the main page (i.e. only show read posts, or only show unread posts, or show everything). 
* **Sort By**: Indicates how the data in the table should be sorted (i.e. by what column in the table).
* **Sort Order**: Indicates how data should be sorted, ascending or descending.

If the Filter On, Sort By, or Sort Order settings are ignored the main **Posts** page will still work fine (and any changed settings will be saved). 

## Conversation Settings

These settings control how conversations are displayed:

* **Tumblr Username**: The username you use on Tumblr
* **URL for your Avatar**: The URL to where your Tumblr Avatar is located

The values are **read-only**. When the conversation XML file is imported, the application will automatically determine these two values.

## Upload Post XML

This section is used for importing all posts into the application. Use the file chooser to upload the `posts.xml` file from the Tumblr export. *Uploading overwrites/destroys any data that had previously been uploaded.*

## Upload Conversation XML

This section is used for importing all conversations into the application. Use the file chooser to upload the `messages.xml` file from the Tumblr export. *Uploading overwrites/destroys any data that had previously been uploaded.*

# Use TEV

Once data has been imported into the application, it can be used to view posts and conversations.

## Posts

On the posts page there is a table listing all posts that have been imported. Clicking each post will open a window with a viewer -- either on the side, in "reading pane" format, or as a pop-up window -- and will also mark the post **read**. Once a post has been marked read, it can be marked **unread** again, by clicking the **Mark Unread** link.

The controls on this page (or on the **Settings** page) can be used to control how the table is sorted, and whether read, unread, or all posts are displayed.

### Viewing Posts: Images

One special note is on viewing image posts. Not all of the images get exported, some get missed. The good news, however, is that the posts XML from Tumblr has the original links to the photos on Tumblr's website; they're not "linked" to the downloaded media. 

For this reason, the screen for viewing Photo posts also includes a button for "fixing" a photo post by going to Tumblr, fetching the live images associated with the post, downloading them, renaming them to be consistent with the other photos downloaded (since TEV depends on that format), and refreshing the viewer page to show the newly downloaded images. 

This process won't always work, but it's one more attempt to do what Tumblr's export originally failed to do.

## Conversations

On the conversations page is a word cloud listing all of the participants with whom you've had conversations in Tumblr. The number of messages exchanged with each user controls how big the name is in the cloud. 

In the Tumblr export, users have `-deactivated` or `-deactivatedyyyymmdd` appended to their name if they have deactivated their accounts; TEV strips that back out of the name. So `wm4afs-deactivated` or `wm4afs-deactivated20190101` will simply become `wm4afs` which was the user's original Tumblr name.

Clicking any name from the word cloud will open a pop-up browser and display the conversation with that user.

## Troubleshooting

There are a couple of things users can do to fix the application, if it's behaving badly.

### Updating the application

TEV operates out of a web browser, and, as such, some of the code for the TEV application runs inside the browser. This means that some of the application's code gets cached in the browser. From a performance standpoint this is a good thing, but it can cause problems when updates are made to the application, since older versions of the code may be cached in the browser.

Anytime a new version of the TEV application is downloaded, go to the main page (the index, or post listing page), and press *Ctrl+F5* to force the browser to re-download any files that may previously have been cached. To be safe, the same should be done on the Conversations and Settings pages.

### Fixing the HTTP listening port

The application runs via a web server, which it assumes will run on port `8080`. If the machine already *has* a web server running, however, port `8080` may already be taken. If this is the case, the application can be forced to use another port. For example, to have it run on port 8090, use the following to start the application instead:

```
java -Dserver.port=8090 -jar tev-v2.0.0-alpha.jar
```

### Cleaning the Database

The first time the application is started, it creates a database. This database is placed in directory named `hsql/` under the directory where the application's `JAR` file resides. All of the application's data can be removed by deleting that `hsql/` directory and its contents. The next time the application is started, a new, clean database will be created.

Of course the previously saved post, conversation, and settings data will all be wiped out, and the application will start from scratch.