## Chan-chan

A lightweight command-line scraper designed to batch-download SFW and NSFW anime images and media from 4chan and 8chan threads and boards.

<img width="1920" height="1280" alt="Logo" src="https://github.com/user-attachments/assets/fe0b0813-1cca-41ad-ab9a-00fd287b2189" />

> [!WARNING]
> NSFW images are supported. Not recommended for minors. Some features are only suited for users who are 18+ years of age!

## Features

* Multi-Platform Support: Scrapes threads and catalogs from both 4chan and 8chan.
* Content Filtering: Toggle between SFW and NSFW boards or filter threads by specific keywords and tags.
* High-Resolution Downloads: Automatically grabs original, full-resolution images and webms rather than thumbnails.
* Duplicate Prevention: Skips already-downloaded files using MD5 hash checks or filename tracking.
* Organized Output: Automatically sorts downloaded media into folders structured by site, board, and thread ID.
* Rate Limiting: Built-in request delays to respect API guidelines and prevent IP bans.

## Prerequisites

* Linux® system
* Your brain
* Basic compilation and installation libraries for C (eg. CMake)

## Installation

   1. Clone the repository:
   
   git clone https://github.com
   cd Chan-chan
   
   2. Run! 
   

### Basic Thread Download

Download all images from a specific thread URL:

--url "https://4chan.org"

## Scrape an Entire Board

Download media from all active threads on a specific board (e.g., /a/ for anime):

--site 4chan --board a --sfw

## Include NSFW Boards

Pass the --nsfw flag to allow scraping from adult-oriented boards (e.g., /h/ or /e/):


## Disclaimer

This tool is intended for personal archival and educational purposes only. Users are responsible for complying with the terms of service of the respective websites, respecting rate limits, and adhering to local laws regarding the downloading and storage of copyrighted or adult content.

## License

This project is unlicensed! No license to disturb you. It's however, completely open-source.
