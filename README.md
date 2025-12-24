# RDK-E Test Subset Manifest Repository

This is a **test subset** of the RDK-E middleware manifest, designed for quick testing of manifest ingestion, parallel processing, and BitBake dependency extraction.

## Overview

- **Base Manifest**: `rdke-middleware-base.xml` (26 repos)
- **Product Manifest**: `raspberrypi4-64-test.xml` (23 repos, includes base)
- **Total Repos**: 49 repos (under 50 limit for testing)

## Structure

### Base Manifest (`rdke-middleware-base.xml`)
Contains core RDK-E components:
- Build scripts and support layers
- Configuration repos
- Core Yocto layers (poky, meta-openembedded)
- RDK-specific layers
- Common Yocto meta layers with SRC_URI dependencies

### Product Manifest (`raspberrypi4-64-test.xml`)
Includes the base manifest and adds:
- Raspberry Pi 4 product-specific layers
- Vendor release layers
- Additional meta layers with SRC_URI dependencies and patches

## Features for Testing

✅ **Manifest Hierarchy**: Base + Product manifests (tests hierarchy detection)  
✅ **SRC_URI Dependencies**: Multiple repos with BitBake SRC_URI dependencies  
✅ **Patches**: Repos that include patch files  
✅ **Parallel Processing**: Tests parallel manifest ingestion  
✅ **BitBake Cloning**: Tests aggressive parallel BitBake dependency cloning  

## Usage

```bash
# Initialize repo with base manifest
repo init -u https://github.com/YOUR_USER/test-rdke-subset.git -b main -m rdke-middleware-base.xml

# Or use product manifest (includes base automatically)
repo init -u https://github.com/YOUR_USER/test-rdke-subset.git -b main -m raspberrypi4-64-test.xml

# Sync all repositories
repo sync -j4
```

## Testing with Kavia

1. Create a new project in Kavia
2. Use manifest URL: `https://github.com/YOUR_USER/test-rdke-subset.git`
3. Select manifest: `raspberrypi4-64-test.xml`
4. The system should:
   - Detect base manifest and skip it (hierarchy detection)
   - Process only the product manifest
   - Extract SRC_URI dependencies in parallel
   - Clone BitBake dependencies aggressively in parallel
   - Apply patches where applicable

## Expected Results

- **Repos Processed**: ~49 repos
- **BitBake Dependencies**: ~200-500 (varies by repos)
- **Total Clones**: ~250-550 repos
- **Processing Time**: 10-20 minutes with parallel processing

## Notes

- This is a **subset** for testing purposes
- Real RDK-E has many more repositories
- Some repos may not exist or may have moved (test with real repos)
- Adjust repo paths/names as needed for your testing environment

