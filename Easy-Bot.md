* Introduction
* Requirements
* Quick Setup
* Limitaions
* Settings Overview

## Don't use Pixiv for now. Needs a lot more testing

## Introduction
This project was to compile the 100+ "easy image" bots into one complete open source project.

## Requirements
* Python 2.7+
* [Tweepy](https://github.com/tweepy/tweepy)
* (If using Pixiv/Danbooru/Safebooru/Sanakaku) [BeautifulSoup3](http://www.crummy.com/software/BeautifulSoup/bs3/)
* (If using Dropbox) [Dropbox Python](https://pypi.python.org/pypi/dropbox)

## Quick Setup
1. Download Bot.pt and Settings.py
2. Set up a Twitter App to get your API key (https://apps.twitter.com/).
3. Edit the Settings.py to your needs.

## Limitations
**Twitter:** Just API limits, read them up here: [Part 1](https://dev.twitter.com/rest/public/rate-limits) [Part 2](https://dev.twitter.com/rest/public/rate-limiting)

**XML:** If the XML entries are at 5000+ you might see it go 3 seconds slower.

**Random:** None.

**Pixiv:** -Soon-

**Danbooru:** God this site is awful. 2 Tag limit. If you want SFW images you can only use one tag. If you want to order by ratings AND be SFW you have no tags to work with.

**Safebooru:** Tag limit is huge, nothing to worry about.

**Sankaku:** Limited to 3. If logged in - limited to 9.

**Dropbox:** None.

## Settings Overview
###credentials
**consumer_key -** Your Twitter App consumer key

**consumer_secret -** Your Twitter App consumer secret

**access_token -** Your Twitter App consumer access token

**access_token_secret -** Your Twitter App access token secret

###settings
**These are your global settings for that bot.**

**twitter_handle -** Not needed for now.

**start_delay -** The delay on your first post.

**time_delay -** The delay between each post.

**post_type -** What you want to post with (Options: xml, random, pixiv, danbooru, safebooru, sankaku, dropbox)

**More info on these types below!**

**download_images -** Keep the images that are downloaded (images are kept for 20 seconds (to post) then deleted.

**download_to -** Where to save images.

**file_names -** What to name your images.

**More info on options to name them below!**

**max_ignore -** The max number of files to ignore (the more the less chance of a repost)

**ignore_cosplay -** If you want a specific person (i.e. with safebooru tagging) you can ignore other people cosplaying as them.

**ignore_long_imgs -** Long (in height) images don't look good in Tweetdeck.

###xml_settings