When importing videos from the Brightcove VideoCloud Media API, the plugin should check if the video has previously been imported and a post created for it.

If there is no post, then create a post.
 - Save the thumbnail image for the video from Brightcove and attach it to the post as the featured image.
 - Use the Brightcove video name as the post title.
 - Use the Brightcove Short Description as the post excerpt.
 - Use the Brightcove tags, except for the meta-tag indicating it's ready to import as a post, as post tags.
 - Use selected Brightcove tags as post categories, as subcategories of the Video category.
 - Use a shortcode with the video ID to embed a 

If the video has been previously imported and there is a corresponding post, check to see if the information from the API is different from what's currently in the post.

If the information is different, import the new information overwriting the existing post (but retaining the original post ID and URL). 