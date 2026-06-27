# social-media-automation

Automated video content pipeline that takes a script → AI avatar video (HeyGen) → auto-posts to Instagram, TikTok, and YouTube using Make.com.

## What This Does

Turns a written script into a published short-form video across 3 platforms — fully automated.

**Pipeline:**
1. Script input → HeyGen AI avatar generates video
2. Make.com webhook receives completed video
3. Auto-posts to Instagram Reels, TikTok, and YouTube Shorts
4. Logs post URLs and engagement data to Google Sheets

## Tech Stack

- HeyGen API (AI avatar video generation)
- Make.com (automation orchestration)
- Instagram Graph API
- TikTok Content Posting API
- YouTube Data API v3
- Google Sheets API (logging)

## Use Case

Built for J2DAO — an AI-assisted e-commerce and content agency. Used to repurpose product demos, tutorials, and promotional content across social platforms without manual uploads.

## Results

- 3x faster content distribution
- Consistent cross-platform posting schedule
- Zero manual uploading after initial setup

## Setup

1. Clone this repo
2. Add your API keys to `.env` (see `.env.example`)
3. Import the Make.com blueprint JSON from `/blueprints`
4. Connect your HeyGen account webhook to Make.com
5. Run a test script through the pipeline

## Connect

Built by Jorge Ortiz · [jorgeortiz3333@gmail.com](mailto:jorgeortiz3333@gmail.com) · Open to remote roles in social media automation and growth marketing.
