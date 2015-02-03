# Why This Plugin Exists

This plugin exists to solve a very specific problem we face at Hoy. Our video team uses [Brightcove VideoCloud](https://videocloud.brightcove.com/) as a platform to store and serve their original content, and we publish on the web at [vivelohoy.com](http://vivelohoy.com/) using [WordPress](http://wordpress.org/) hosted at [WPEngine](http://wpengine.com).

Our video team, and really our entire team, is very small and there is no one dedicated to publishing videos to the web. Everyone wears many hats; for example, the video producer who was out in the field shooting video and conducting interviews will come back to the office, edit and produce the video piece, handle the uploading of the video to Brightcove, add the metadata, and publish to the website all on his own.

We operate on tight deadlines, with a nightly TV newscast and a daily newspaper, with publishing to the web a priority on top of that. As a result of all the work that each person may be doing, we need to optimize the video publishing workflow to the web site by removing time-wasting bottlenecks.

## DRY - Don't Repeat Yourself

There is a good bit of repetitive, manual work in the upload process.

1. Upload a video to Brightcove
2. Add metadata to the video in Brightcove
3. Get the embed code to publish on the website
4. Create a new post on vivelohoy.com admin site
5. Add a featured image to the post using a manually taken screenshot of the video
6. Copy the metadata that was entered in Brightcove to the new post - excerpt, title, tags, categories, post body
7. Review appearance of the post
8. Schedule the publishing of the post

A lot of this work is simply taking what was already entered in to Brightcove and transferring it manually to a WordPress post.

## Where This Plugin Comes In

We want to limit the manual steps involved in creating a post on vivelohoy.com and bringing over data from Brightcove. We want to enable our content publishers to just use the Brightcove VideoCloud interface, and have the videos automatically appear on the website without further work.

This plugin uses the [Brightcove VideoCloud Media API](http://docs.brightcove.com/en/video-cloud/media/guides/quick-start.html) to find uploaded videos that have been indicated as ready to publish to the website, and creates posts with associated metadata using the information retrieved from the API. This plugin is run automatically on a periodic basis using the wp-cron scheduling system, and can also be run on-demand.