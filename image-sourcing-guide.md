# Image Sourcing Guide for Mock Listings

## Current Status
The mock-listings.json already includes image URLs from Unsplash (a free stock photo service). These are working placeholder images that demonstrate real Toyota vehicles.

## Using Firecrawl API for Real Dealership Images

If you want to fetch actual dealership images using Firecrawl API, follow these steps:

### Setup
1. Install Firecrawl client:
```bash
npm install @mendable/firecrawl-js
```

2. Get your Firecrawl API key from https://www.firecrawl.dev/

3. Set environment variable:
```bash
export FIRECRAWL_API_KEY=your_api_key_here
```

### Script to Fetch Dealership Images

Create a file `scripts/fetch-vehicle-images.js`:

```javascript
const FirecrawlApp = require('@mendable/firecrawl-js');

const app = new FirecrawlApp({ apiKey: process.env.FIRECRAWL_API_KEY });

async function fetchVehicleImages() {
  const listings = require('../data/mock-listings.json');
  const updateCount = 0;

  for (const listing of listings) {
    const query = `${listing.year} Toyota ${listing.model} for sale`;

    try {
      const result = await app.scrapeUrl(
        `https://www.autotrader.com/cars-for-sale/searchresults.jsp?searchByMakeModel=true&makes=Toyota&models=${listing.model}`,
        { formats: ['markdown'] }
      );

      // Extract image URLs from the scraped content
      const imageUrls = extractImageUrls(result.markdown);

      if (imageUrls.length > 0) {
        // Pick a random image or rotate through available ones
        listing.image = imageUrls[Math.floor(Math.random() * imageUrls.length)];
        updateCount++;
      }
    } catch (error) {
      console.log(`Error fetching images for ${listing.model}:`, error.message);
    }
  }

  console.log(`Updated ${updateCount} listings with real images`);
  return listings;
}

function extractImageUrls(markdown) {
  // Extract image URLs from markdown
  const imageRegex = /!\[.*?\]\((.*?)\)/g;
  const matches = [];
  let match;

  while ((match = imageRegex.exec(markdown)) !== null) {
    matches.push(match[1]);
  }

  return matches;
}

// Run if this is the main module
if (require.main === module) {
  fetchVehicleImages().then(listings => {
    const fs = require('fs');
    fs.writeFileSync('./data/mock-listings-with-real-images.json',
      JSON.stringify(listings, null, 2));
    console.log('Updated mock listings saved to mock-listings-with-real-images.json');
  });
}
```

### Usage
```bash
node scripts/fetch-vehicle-images.js
```

## Alternative: Direct Image APIs

### AutoTrader API
- Requires business license
- Most comprehensive dealership image library
- Contact: partnerships@autotrader.com

### Edmunds API
- Free tier available
- Good vehicle metadata and images
- Sign up: https://developer.edmunds.com/

### Unsplash (Current)
- Free unlimited images
- No API key required
- Already integrated in current mock-listings.json

## Notes
- Current images are from Unsplash (generic Toyota models)
- Images rotate for variety but may show same car
- For production, consider caching images to avoid API rate limits
- Always verify image usage rights before deploying to production
