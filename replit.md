# RSEPP (Relationships and Sexual Education Preservation Project) Website

## Overview
This is a static HTML website for the Relationships and Sexual Education Preservation Project (RSEPP), created by Wellington East Girls' Year 13 students studying Level 3 Sociology for NCEA. The website aims to raise awareness about the importance of maintaining current RSE guidelines in New Zealand schools.

## Project Structure
- **Frontend**: Static HTML/CSS website with 4 main pages
- **Technology Stack**: HTML5, CSS3, JavaScript (minimal), Google Fonts
- **Server**: Python HTTP server serving static files on port 5000

## Pages
- `index.html` - Homepage with project introduction and current RSE policy information
- `aboutus.html` - Information about the RSEPP team and contact details
- `resources.html` - Educational resources and external links
- `moreinformation.html` - Detailed information about RSE and embedded video content

## Architecture
- **Type**: Static website (frontend-only)
- **Deployment**: Configured for autoscale deployment using Python HTTP server
- **Port**: 5000 (configured for Replit environment)
- **Hosting**: Binds to 0.0.0.0 to work with Replit's proxy system

## Recent Changes (Sept 13, 2025)
- Fixed HTML syntax errors across all pages (missing quotes, malformed attributes)
- Created missing `script.js` file referenced in all HTML pages
- Set up Python HTTP server workflow on port 5000
- Configured deployment settings for production
- All pages tested and verified working correctly

## Development Setup
- Python 3.11 installed for HTTP server
- Workflow configured: `python -m http.server 5000 --bind 0.0.0.0`
- All static assets (images, CSS, JS) loading correctly
- Navigation between pages working properly

## User Preferences
- Project imported from GitHub, maintaining original structure and content
- Fixed technical issues while preserving original design and layout
- Focused on functionality over styling changes

## Current State
✅ **Fully Functional** - Website is running and accessible on port 5000
✅ **All Pages Working** - Navigation and content loading correctly  
✅ **Deployment Ready** - Configured for Replit's autoscale deployment
✅ **Import Complete** - Successfully migrated from GitHub to Replit environment