# Census Reporter - Comprehensive Project Analysis

**Analysis Date:** November 16, 2025
**Analyzed By:** Claude (Anthropic AI)
**Project:** Census Reporter - Making Census Data Easy to Use

---

## Executive Summary

Census Reporter is a sophisticated Django-based web application designed to democratize access to United States Census data, with a particular focus on serving journalists and researchers working under deadline pressure. Funded by the Knight News Challenge and developed between March 2013 and June 2014, this project transforms complex American Community Survey (ACS) data into accessible, visual, and contextually meaningful information.

**Key Metrics:**
- **41 Python files** implementing core functionality
- **26 JavaScript files** providing rich client-side features
- **68 HTML templates** covering all user-facing features
- **1,079 lines** in main view controller
- **1,288 lines** in profile generator
- **Zero local database** - fully API-driven architecture
- **Aggressive caching** via Redis and AWS S3
- **15+ years** of ACS data coverage (2007-2023)

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Technology Stack](#technology-stack)
3. [Architecture](#architecture)
4. [Core Components](#core-components)
5. [Key Features](#key-features)
6. [Data Flow](#data-flow)
7. [Deployment](#deployment)
8. [API Reference](#api-reference)
9. [Development Guide](#development-guide)
10. [Performance Optimization](#performance-optimization)

---

## Project Overview

### Mission Statement

Census Reporter exists to make American Community Survey data easier to find and understand, particularly for journalists who need accurate demographic information on deadline.

### Core Objectives

1. **Accessibility** - Transform complex Census tables into intuitive visualizations
2. **Speed** - Provide fast access through aggressive caching strategies
3. **Context** - Offer meaningful comparisons and explanations
4. **Shareability** - Enable embedding of charts and data in news stories
5. **Education** - Document Census concepts for non-experts

### Target Audience

- **Primary:** Journalists covering local communities
- **Secondary:** Researchers, policy makers, educators
- **Tertiary:** General public interested in demographic data

### Historical Context

- **Funding:** Knight News Challenge
- **Development Period:** March 2013 - June 2014
- **Ongoing:** Active maintenance and updates
- **Latest Update:** Django 5.1.5, Python 3.11 (current)

---

## Technology Stack

### Backend Technologies

#### Core Framework
- **Python 3.11** - Modern Python runtime
- **Django 5.1.5** - Web framework
- **Gunicorn** - WSGI HTTP server (10 workers)

#### Key Dependencies

**Data & Caching:**
```
requests==2.32.3              # HTTP client
requests-cache==1.2.0         # API response caching
redis==3.5.3                  # Cache backend
django-redis-cache==3.0.0     # Django Redis integration
```

**Storage & Services:**
```
boto==2.49.0                  # AWS S3 integration
whitenoise==5.2.0            # Static file serving
```

**Utilities:**
```
lxml==4.9.1                  # XML processing
newrelic==9.6.0              # Application monitoring
django-cors-headers==4.6.0   # CORS handling
```

### Frontend Technologies

#### Build System
- **Parcel 2.13.3** - Zero-config module bundler
- **npm** - Package management

#### JavaScript Libraries

**Mapping:**
- Mapbox GL 2.3.1 - Modern vector maps
- Leaflet - Alternative mapping library
- Turf.js 6.4.0 - Geospatial analysis

**Visualization:**
- D3.js - Data visualization (via vendor files)
- Custom charts.js (54KB) - Chart rendering

**UI Components:**
- Typeahead.js - Autocomplete search
- jQuery - DOM manipulation

### Infrastructure

**Caching Strategy:**
```
┌──────────────────────────────────────┐
│  Layer 1: Redis (API Response Cache) │
│  - Never expires                      │
│  - request-cache implementation       │
└──────────────────────────────────────┘
           ▼
┌──────────────────────────────────────┐
│  Layer 2: View Cache (1 week)        │
│  - @cache_page decorator              │
│  - Filesystem or Redis backend        │
└──────────────────────────────────────┘
           ▼
┌──────────────────────────────────────┐
│  Layer 3: S3 Pre-computed Profiles    │
│  - JSON files on embed.censusreporter │
│  - Permanent storage                  │
└──────────────────────────────────────┘
```

**Storage:**
- AWS S3 (embed.censusreporter.org) - Pre-computed profiles and chart data
- No traditional database - stateless architecture

**Monitoring:**
- New Relic APM - Application performance monitoring
- StatsD/Telegraf - Metrics collection

---

## Architecture

### High-Level System Design

```
┌─────────────────────────────────────────────────────────┐
│                    USER BROWSERS                         │
└────────────────────┬────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────┐
│              DJANGO WEB APPLICATION                      │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │
│  │   Views      │  │  Templates   │  │  Static      │  │
│  │  (views.py)  │  │  (68 HTML)   │  │  (CSS/JS)    │  │
│  └──────────────┘  └──────────────┘  └──────────────┘  │
│  ┌──────────────────────────────────────────────────┐  │
│  │         Profile Generator (profile.py)            │  │
│  │  - geo_profile()                                  │  │
│  │  - enhance_api_data()                             │  │
│  │  - RPN calculator                                 │  │
│  └──────────────────────────────────────────────────┘  │
│  ┌──────────────────────────────────────────────────┐  │
│  │         API Client (ApiClient class)              │  │
│  │  - get_geoid_data()                               │  │
│  │  - get_data()                                     │  │
│  │  - get_parent_geoids()                            │  │
│  └──────────────────────────────────────────────────┘  │
└─────────────┬──────────────────────┬───────────────────┘
              │                      │
              ▼                      ▼
┌──────────────────────┐  ┌──────────────────────┐
│   Redis Cache        │  │   AWS S3 Bucket      │
│  (API Responses)     │  │  (Pre-computed       │
│  - Never expires     │  │   JSON profiles)     │
└──────────────────────┘  └──────────────────────┘
              │
              ▼
┌─────────────────────────────────────────────────────────┐
│          Census Reporter API                             │
│          api.censusreporter.org                          │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │
│  │ Geography    │  │ Table Data   │  │ Metadata     │  │
│  │ Search       │  │ Retrieval    │  │ & Docs       │  │
│  └──────────────┘  └──────────────┘  └──────────────┘  │
└─────────────────────────────────────────────────────────┘
```

### Project Directory Structure

```
censusreporter/
├── censusreporter/              # Main Django application
│   ├── apps/
│   │   └── census/              # Core census app
│   │       ├── __init__.py
│   │       ├── admin.py
│   │       ├── context_processors.py
│   │       ├── models.py        # (Minimal - no DB models)
│   │       ├── profile.py       # ⭐ Profile generation (1,288 lines)
│   │       ├── topics.py        # Topic/CMS data
│   │       ├── urls.py          # URL routing
│   │       ├── utils.py         # Utilities and constants
│   │       ├── views.py         # ⭐ View controllers (1,079 lines)
│   │       ├── management/      # Django management commands
│   │       │   └── commands/
│   │       ├── static/          # Frontend assets
│   │       │   ├── css/
│   │       │   ├── js/
│   │       │   ├── img/
│   │       │   └── fonts/
│   │       └── templates/       # ⭐ HTML templates (68 files)
│   │           ├── profile/
│   │           ├── table/
│   │           ├── topics/
│   │           ├── homepage.html
│   │           └── ...
│   ├── config/                  # Configuration
│   │   ├── __init__.py
│   │   ├── base/               # Base settings
│   │   │   ├── settings.py
│   │   │   └── urls.py
│   │   ├── dev/                # Development settings
│   │   │   └── settings.py
│   │   └── prod/               # Production settings
│   │       └── settings.py
│   └── bin/                    # Import/utility scripts
├── js-src/                     # ⭐ JavaScript source (26 files)
│   ├── app.js
│   ├── charts.js              # Chart rendering (54KB)
│   ├── comparisons.js         # Comparison views (78KB)
│   ├── cr-leaflet.js          # Leaflet integration
│   ├── maps/
│   └── ...
├── embed.censusreporter.org/   # Embed-related files
├── server/                     # Server configurations
│   ├── gunicorn.conf
│   └── nginx/
├── Dockerfile                  # ⭐ Container definition
├── docker-compose.yml          # Local development
├── requirements.txt            # ⭐ Python dependencies
├── package.json               # ⭐ Node.js dependencies
├── manage.py                  # Django management
├── README.md
└── LICENSE
```

---

## Core Components

### 1. Profile Generator (`profile.py`)

The heart of Census Reporter - generates comprehensive demographic profiles for any US geography.

#### Main Function: `geo_profile(geo_id, acs_release)`

**Purpose:** Assembles complete demographic profile for a geography

**Parameters:**
- `geo_id` (str): Geography identifier (e.g., '16000US5367000')
- `acs_release` (str): ACS release ('latest', 'acs2023_5yr', etc.)

**Returns:** Dictionary with structured profile data

**Data Categories:**
1. **Demographics**
   - Total population
   - Age & sex distribution
   - Median age (total, male, female)
   - Race & ethnicity breakdown

2. **Economics**
   - Per capita income
   - Median household income
   - Income distribution
   - Poverty rates
   - Employment status
   - Commute times

3. **Families**
   - Marital status
   - Fertility rates
   - Household composition
   - Family types

4. **Housing**
   - Total housing units
   - Occupancy rates
   - Ownership vs. rental
   - Home values
   - Rent amounts
   - Year structure built
   - Migration patterns

5. **Social**
   - Educational attainment
   - Languages spoken
   - Veterans status
   - Place of birth
   - Foreign-born population

**ACS Tables Queried (Sample):**
```python
# Demographics
'B01001',  # Sex by Age
'B01002',  # Median Age by Sex
'B03002',  # Hispanic or Latino Origin by Race

# Economics
'B19301',  # Per Capita Income
'B19013',  # Median Household Income
'B17001',  # Poverty Status
'B23025',  # Employment Status

# Housing
'B25001',  # Housing Units
'B25002',  # Occupancy Status
'B25077',  # Median Home Value
'B25064',  # Median Gross Rent

# Social
'B15002',  # Sex by Educational Attainment
'C16001',  # Language Spoken at Home
```

#### API Client Class

**Purpose:** Manages all interactions with Census API

**Key Methods:**

```python
class ApiClient:
    def get_geoid_data(self, geoid):
        """Fetch geography metadata"""

    def get_parent_geoids(self, geoid):
        """Get parent geography chain"""

    def get_data(self, table_ids, geoids, acs_release='latest'):
        """Fetch ACS table data"""
```

**Features:**
- Automatic caching via requests-cache
- Redis backend (never expires)
- Handles errors gracefully
- Supports batch requests

#### Data Enhancement: `enhance_api_data()`

**Purpose:** Post-process raw API data with comparative statistics

**Enhancements:**
1. **Index Values** - Compare to parent geographies
   - Formula: `(value / parent_value) * 100`
   - Enables comparisons like "23% higher than state average"

2. **Error Ratios** - Calculate reliability of estimates
   - Formula: `(margin_of_error / estimate) * 100`
   - Flags unreliable estimates (high MOE)

3. **Metadata** - Add geography names, relationships

4. **Calculations** - Execute RPN formulas for derived statistics

#### RPN (Reverse Polish Notation) Calculator

**Purpose:** Compute derived statistics from raw table columns

**Example:**
```python
# Calculate percentage of population that is male children
formula = 'B01001003 B01001004 + B01001001 / %'
# B01001003: Male, under 5 years
# B01001004: Male, 5 to 9 years
# B01001001: Total population
# Operations: Add first two, divide by total, convert to %
```

**Supported Operations:**
- `+`, `-`, `*`, `/` - Arithmetic
- `%` - Convert to percentage
- `index` - Calculate index value vs. parent
- Custom functions for margin of error propagation

**Margin of Error Handling:**
- Addition/Subtraction: `sqrt(moe1² + moe2²)`
- Multiplication/Division: Ratio estimation methods
- Percentages: Proportional MOE calculation

### 2. View Controllers (`views.py`)

Handles all HTTP request/response logic.

#### GeographyDetailView

**URL Pattern:** `/profiles/{geoid}-{slug}/`

**Example:** `/profiles/16000US5367000-spokane-wa/`

**Flow:**
```python
1. Extract geoid and slug from URL
2. Validate geoid format
3. Check S3 for pre-computed profile
   ├─ If found: Use S3 JSON
   └─ If not: Call geo_profile()
4. Validate slug matches geography name
   ├─ If mismatch: 301 redirect to correct slug
   └─ If match: Continue
5. Render template with context
```

**Template:** `profile/profile.html`

**Context Data:**
- `geography` - Metadata (name, summary level, etc.)
- `profile_data` - All demographic/economic/social data
- `charts` - Chart definitions for client-side rendering
- `tables` - Related ACS tables

#### TableDetailView

**URL Pattern:** `/tables/{table_code}/`

**Example:** `/tables/B01001/`

**Purpose:** Display metadata and documentation for an ACS table

**Template:** `table/table_detail.html`

**Context Data:**
- `table` - Table metadata (title, universe, topics)
- `columns` - Column definitions
- `related_tables` - Related/nested tables
- `releases` - Which ACS releases include this table

#### DataView

**URL Pattern:** `/data/{view_type}/`

**View Types:**
- `table` - Tabular comparison
- `map` - Choropleth map
- `distribution` - Distribution chart

**Query Parameters:**
- `table` - Table code (e.g., 'B01001')
- `geo_ids` - Comma-separated geography IDs
- `primary_geo_id` - Geography to highlight

**Templates:**
- `data/data_table.html`
- `data/data_map.html`
- `data/data_distribution.html`

#### SearchResultsView

**URL Pattern:** `/search/`

**Query Parameters:**
- `q` - Search query
- `type` - Filter by type (geography, table)

**Features:**
- Geography search via Census API
- Table full-text search
- Address geocoding (Mapbox)
- Autocomplete suggestions

#### TopicView

**URL Pattern:** `/topics/{topic_slug}/`

**Purpose:** Educational content pages

**Examples:**
- `/topics/income/`
- `/topics/race-hispanic/`
- `/topics/poverty/`

**Content:**
- Concept explanations
- Related tables
- "Why we ask" context
- Question screenshots

### 3. Frontend JavaScript

#### Chart Rendering (`charts.js`)

**Supported Chart Types:**
1. **Pie Charts** - Race/ethnicity, simple proportions
2. **Column Charts** - Vertical bars for categories
3. **Grouped Column** - Side-by-side comparisons
4. **Bar Charts** - Horizontal bars (auto-switches on mobile)
5. **Grouped Bar** - Horizontal side-by-side
6. **Histogram** - Age distributions

**Features:**
- Responsive design (column ↔ bar based on width)
- D3.js-based rendering
- Madlib-style comparisons
- Accessibility support
- Embeddable (via iframe or data)

**Example Usage:**
```javascript
var chartData = {
    chartType: 'pie',
    chartDataID: 'race-ethnicity',
    chartData: [
        {name: 'White', value: 12345, moe: 234},
        {name: 'Black', value: 5678, moe: 123}
    ]
};

chartDataProcessor.makeChart(chartData, container);
```

#### Comparison Views (`comparisons.js`)

**Features:**
- Table view with sorting
- Map view with choropleths
- Distribution view with histograms
- Geography picker
- Download options (CSV, Excel, etc.)

**Map Integration:**
- Leaflet for base maps
- Mapbox tiles
- Custom choropleth coloring
- Interactive tooltips
- Geography boundary drawing

#### Search & Navigation

**Typeahead Search:**
- Real-time suggestions
- Geography name autocomplete
- Table keyword search
- Debounced API calls

**Address Geocoding:**
- Mapbox Geocoding API
- Converts addresses to geographies
- Finds containing census tracts/blocks

---

## Key Features

### 1. Comprehensive Geography Coverage

**Summary Levels Supported:**
- `010` - Nation
- `020` - Regions
- `030` - Divisions
- `040` - States
- `050` - Counties
- `060` - County Subdivisions
- `140` - Census Tracts
- `150` - Block Groups
- `160` - Places
- `310` - Metro/Micro Statistical Areas
- `314` - Metro Divisions
- `500` - Congressional Districts
- `860` - ZIP Code Tabulation Areas (ZCTAs)
- `950` - School Districts
- `610` - State Legislative Districts (Upper)
- `620` - State Legislative Districts (Lower)
- `250` - Native Areas
- `795` - PUMAs
- And many more...

**Geography Identifier Format:**
```
{sumlev}00US{identifier}

Examples:
01000US              → United States
04000US53            → Washington State
05000US53063         → Spokane County, WA
16000US5367000       → Spokane city, WA
14000US53063000100   → Census Tract 1, Spokane County
86000US99201         → ZCTA 99201
```

**Geography Hierarchy Navigation:**
- Automatic parent geography detection
- "Also on this page" showing other geographies
- Boundary maps showing context

### 2. ACS Release Management

**Supported Releases:**
- 1-year estimates (2007-2023)
- 3-year estimates (discontinued after 2013)
- 5-year estimates (2009-2023)

**"Latest" Release Logic:**
```python
if population >= 65,000:
    use 1-year estimate (most current)
else:
    use 5-year estimate (more reliable)
```

**Release Selector:**
- Users can override automatic selection
- Compare across years
- Access historical data

### 3. Data Visualization

**Chart Types in Detail:**

**Age Distribution Histogram:**
```
Population by Age Range
│
│ ████████
│ ████████
│ ████████  ██████
│ ████████  ██████  ████
│ ████████  ██████  ████  ██
└─────────────────────────────
  0-9  10-19 20-29 30-39 40+
```

**Race/Ethnicity Pie Chart:**
- Color-coded segments
- Percentage labels
- Hover tooltips with counts and MOE

**Income Column Chart:**
- Grouped by income brackets
- Comparative overlays
- MOE error bars

**Features Across All Charts:**
- Responsive sizing
- Print-friendly
- Embeddable
- Downloadable as PNG/SVG
- Accessible (ARIA labels)

### 4. Comparative Analysis

**Index Values:**
Every statistic includes comparison to parent:
- "23% higher than Washington"
- "Similar to Spokane County"
- "15% lower than national average"

**Madlib Comparisons:**
Natural language like:
- "a little more than"
- "about the same as"
- "significantly less than"

Based on deviation bands:
- ±3%: "about the same"
- 3-10%: "a little more/less"
- 10-25%: "more/less"
- 25%+: "significantly more/less"

### 5. Data Export

**Format Options:**
1. **CSV** - Spreadsheet-friendly
2. **Excel** - Multi-sheet workbooks
3. **GeoJSON** - Geographic data with geometries
4. **KML** - Google Earth format
5. **Shapefile** - GIS format

**Export Endpoints:**
```
/1.0/data/download/latest?
    table_ids=B01001,B19013&
    geo_ids=16000US5367000,04000US53&
    format=csv
```

### 6. Embeddable Charts

**Workflow:**
1. User views geography profile
2. Clicks "embed" on chart
3. System generates JSON on S3
4. Provides iframe code
5. External sites embed chart

**S3 Path Structure:**
```
embed.censusreporter.org/
└── 1.0/
    └── data/
        └── charts/
            └── {release_id}/
                └── {geo_id}/
                    └── {chart_data_id}.json

Example:
embed.censusreporter.org/1.0/data/charts/
    ACS_2023_5-year/16000US5367000/
    demographics-age-distribution_by_decade-total.json
```

**CORS Configuration:**
- Headers allow cross-origin requests
- Enables client-side chart rendering
- No server-side rendering required

### 7. User Geography (Custom Geographies)

**Feature:** Upload custom shapefiles and get aggregated Census data

**Workflow:**
1. User uploads shapefile
2. System processes geometry
3. Aggregates block-level data
4. Provides profile similar to standard geographies

**Status Tracking:**
- Processing
- Complete
- Failed (with error messages)

**Privacy:**
- Public/private options
- Hash-based URLs
- No authentication required for public

---

## Data Flow

### Profile Page Request Flow

```
1. User Request
   GET /profiles/16000US5367000-spokane-wa/
   │
   ▼
2. GeographyDetailView.get()
   │
   ├─► Check S3 for pre-computed profile
   │   URL: embed.censusreporter.org/1.0/data/profiles/
   │        ACS_2023_5-year/16000US5367000.json
   │   │
   │   ├─ Found ──────► Use S3 data ────┐
   │   │                                  │
   │   └─ Not Found                       │
   │      │                               │
   │      ▼                               │
   └─► geo_profile('16000US5367000', 'latest')
       │                                  │
       ├─► ApiClient.get_geoid_data()    │
       │   │                              │
       │   ├─► Check Redis cache          │
       │   │   │                          │
       │   │   ├─ Hit ──► Return cached   │
       │   │   │                          │
       │   │   └─ Miss                    │
       │   │      │                       │
       │   │      ▼                       │
       │   └─► GET api.censusreporter.org/1.0/geo/tiger2023/16000US5367000
       │       │                          │
       │       ├─► Store in Redis         │
       │       └─► Return data            │
       │                                  │
       ├─► ApiClient.get_data([B01001, B19013, ...], ...)
       │   │                              │
       │   ├─► Check Redis cache          │
       │   │   (Same flow as above)       │
       │   │                              │
       │   └─► GET api.censusreporter.org/1.0/data/show/latest?
       │                table_ids=B01001,B19013,...&
       │                geo_ids=16000US5367000,04000US53
       │                                  │
       ├─► enhance_api_data()             │
       │   ├─► Calculate index values     │
       │   ├─► Calculate error ratios     │
       │   ├─► Execute RPN formulas       │
       │   └─► Add metadata               │
       │                                  │
       └─► Return profile dict ───────────┤
                                          │
                                          ▼
3. Render Template
   profile/profile.html
   │
   ├─► Inject profile_data into context
   ├─► Include chart definitions
   └─► Send HTML to browser
       │
       ▼
4. Client-side Rendering
   charts.js processes chart definitions
   │
   ├─► Extract chart data from page
   ├─► Render with D3.js
   └─► Attach event handlers
```

### API Request Caching

```
User → Django View → ApiClient.get_data()
                     │
                     ▼
                  requests.get() [with requests-cache decorator]
                     │
                     ├─► Check cache
                     │   │
                     │   ├─ Cache Hit
                     │   │  │
                     │   │  ├─► Redis GET api:{url_hash}
                     │   │  │   └─► Return cached response
                     │   │  │
                     │   │  └─► Filesystem read (if Redis unavailable)
                     │   │
                     │   └─ Cache Miss
                     │      │
                     │      ▼
                     └─► HTTP GET to api.censusreporter.org
                         │
                         ├─► Store in Redis
                         │   └─► SETEX api:{url_hash} (never expire)
                         │
                         └─► Return response
```

---

## Deployment

### Docker Deployment

**Dockerfile:**
```dockerfile
FROM python:3.11

# Install system dependencies
RUN apt-get update && apt-get install -y \
    libxml2-dev libxslt1-dev

# Create app directory
WORKDIR /app

# Install Python dependencies
COPY requirements.txt .
RUN pip install -r requirements.txt

# Copy application
COPY . .

# Set environment
ENV DJANGO_SETTINGS_MODULE=config.prod.settings
ENV PYTHONPATH=/app/censusreporter

# Collect static files
RUN python manage.py collectstatic --noinput

# Run Gunicorn
CMD gunicorn \
    --workers=10 \
    --bind=0.0.0.0:8000 \
    --timeout=120 \
    --statsd-host=telegraf:8125 \
    --statsd-prefix=censusreporter \
    config.base.wsgi:application
```

**Build & Run:**
```bash
# Build image
docker build -t censusreporter:latest .

# Run container
docker run -d \
    -p 8000:8000 \
    -e REDIS_URL=redis://redis:6379 \
    -e AWS_ACCESS_KEY_ID=xxx \
    -e AWS_SECRET_ACCESS_KEY=yyy \
    --name censusreporter \
    censusreporter:latest
```

### Environment Variables

**Required:**
```bash
DJANGO_SETTINGS_MODULE=config.prod.settings
PYTHONPATH=/app/censusreporter
```

**Optional:**
```bash
# Redis cache
REDIS_URL=redis://localhost:6379

# AWS S3
AWS_ACCESS_KEY_ID=your_access_key
AWS_SECRET_ACCESS_KEY=your_secret_key

# Census API
CENSUSREPORTER_API_URL=https://api.censusreporter.org

# Non-production
BLOCK_ROBOTS=True  # Add robots.txt disallow

# New Relic
NEW_RELIC_LICENSE_KEY=your_key
NEW_RELIC_APP_NAME=Census Reporter
```

### Static File Handling

**WhiteNoise Configuration:**
```python
# config/prod/settings.py

MIDDLEWARE = [
    'django.middleware.security.SecurityMiddleware',
    'whitenoise.middleware.WhiteNoiseMiddleware',  # After security
    # ... other middleware
]

STATICFILES_STORAGE = 'whitenoise.storage.CompressedManifestStaticFilesStorage'
STATIC_ROOT = '/app/staticfiles'
STATIC_URL = '/static/'

# WhiteNoise settings
WHITENOISE_MAX_AGE = 31536000  # 1 year
WHITENOISE_ALLOW_ALL_ORIGINS = True
```

**Build Process:**
```bash
# 1. Build frontend assets
npm install
npm run build  # Parcel builds to censusreporter/apps/census/static/js/

# 2. Collect static files
python manage.py collectstatic --noinput
# Copies to /app/staticfiles/
# WhiteNoise compresses and versions files
```

### Production Settings

**Security:**
```python
DEBUG = False
SECRET_KEY = os.environ.get('SECRET_KEY', 'change-this-in-production')
ALLOWED_HOSTS = ['*']  # Should restrict to actual domains

# HTTPS enforcement (if behind proxy)
SECURE_PROXY_SSL_HEADER = ('HTTP_X_FORWARDED_PROTO', 'https')
```

**Caching:**
```python
# Preferred: Redis
CACHES = {
    'default': {
        'BACKEND': 'redis_cache.RedisCache',
        'LOCATION': os.environ.get('REDIS_URL', 'redis://localhost:6379'),
    }
}

# Fallback: Filesystem
CACHES = {
    'default': {
        'BACKEND': 'django.core.cache.backends.filebased.FileBasedCache',
        'LOCATION': '/tmp/censusreporter_cache',
        'OPTIONS': {'MAX_ENTRIES': 1000000}
    }
}
```

**CORS:**
```python
CORS_ALLOWED_ORIGINS = [
    'https://embed.censusreporter.org',
    'https://censusreporter.org',
]

CORS_URLS_REGEX = r'^/(make-json/.*|geo/.*|table/.*/data\.json)$'
```

### Health Checks

**Endpoint:** `/healthcheck`

**Response:**
```json
{
    "status": "ok",
    "timestamp": "2025-11-16T10:30:00Z"
}
```

**Monitoring:**
- New Relic tracks response times, errors
- StatsD sends metrics to Telegraf
- Logs to stdout (captured by Docker)

---

## API Reference

### Internal URL Patterns

#### Geography Profiles
```
GET /profiles/{geoid}-{slug}/

Parameters:
  - geoid: Geography identifier (e.g., 16000US5367000)
  - slug: URL-friendly name (e.g., spokane-wa)

Example:
  /profiles/16000US5367000-spokane-wa/

Response: HTML page with complete profile
```

#### Table Details
```
GET /tables/{table_code}/

Parameters:
  - table_code: ACS table code (e.g., B01001)

Example:
  /tables/B01001/

Response: HTML page with table metadata and columns
```

#### Data Comparison (Table View)
```
GET /data/table/

Query Parameters:
  - table: Table code (required)
  - geo_ids: Comma-separated geography IDs (required)
  - primary_geo_id: Geography to highlight (optional)
  - release: ACS release (optional, default: latest)

Example:
  /data/table/?table=B01001&geo_ids=16000US5367000,04000US53&primary_geo_id=16000US5367000

Response: HTML table with side-by-side data
```

#### Data Comparison (Map View)
```
GET /data/map/

Query Parameters:
  - table: Table code (required)
  - geo_ids: Comma-separated geography IDs (required)
  - column: Specific column ID (optional)

Example:
  /data/map/?table=B19013&geo_ids=14000US53063*&column=B19013001

Response: HTML page with choropleth map
```

#### Data Comparison (Distribution View)
```
GET /data/distribution/

Query Parameters:
  - table: Table code (required)
  - geo_ids: Comma-separated geography IDs (required)
  - column: Specific column ID (optional)

Example:
  /data/distribution/?table=B01001&geo_ids=05000US53*

Response: HTML page with distribution chart
```

#### Search
```
GET /search/

Query Parameters:
  - q: Search query (required)
  - type: Filter by type (optional: 'geography' or 'table')
  - sumlevs: Comma-separated summary levels (optional)

Example:
  /search/?q=spokane&type=geography

Response: HTML page with search results
```

### External Census API Consumption

The application consumes these endpoints from `api.censusreporter.org`:

#### Geography Metadata
```
GET /1.0/geo/tiger2023/{geoid}

Example:
  /1.0/geo/tiger2023/16000US5367000

Response:
{
    "geometry": null,
    "properties": {
        "display_name": "Spokane, WA",
        "full_geoid": "16000US5367000",
        "sumlevel": "160",
        "population": 228989,
        "aland": 156422517,
        "awater": 2334068
    },
    "type": "Feature"
}
```

#### Geography Parents
```
GET /1.0/geo/tiger2023/{geoid}/parents

Example:
  /1.0/geo/tiger2023/16000US5367000/parents

Response:
{
    "parents": [
        "04000US53",      # Washington State
        "05000US53063",   # Spokane County
        "31000US48260"    # Spokane Metro Area
    ]
}
```

#### Geography Search
```
GET /1.0/geo/search

Query Parameters:
  - q: Search query (required)
  - sumlevs: Comma-separated summary levels (optional)

Example:
  /1.0/geo/search?q=spokane&sumlevs=160,050

Response:
{
    "results": [
        {
            "full_geoid": "16000US5367000",
            "full_name": "Spokane, WA",
            "sumlevel": "160",
            "population": 228989
        },
        ...
    ]
}
```

#### Data Retrieval
```
GET /1.0/data/show/{release}

Query Parameters:
  - table_ids: Comma-separated table codes (required)
  - geo_ids: Comma-separated geography IDs (required)

Example:
  /1.0/data/show/latest?table_ids=B01001,B19013&geo_ids=16000US5367000,04000US53

Response:
{
    "tables": {
        "B01001": {
            "title": "Sex by Age",
            "universe": "Total population",
            "columns": {...}
        }
    },
    "data": {
        "16000US5367000": {
            "B01001": {
                "estimate": {
                    "B01001001": 228989,
                    "B01001002": 114234,
                    ...
                },
                "error": {
                    "B01001001": 0,
                    "B01001002": 234,
                    ...
                }
            }
        }
    },
    "geography": {
        "16000US5367000": {
            "name": "Spokane, WA"
        }
    }
}
```

#### Table Metadata
```
GET /1.0/tabulation/{table_code}

Example:
  /1.0/tabulation/B01001

Response:
{
    "tabulation_code": "B01001",
    "table_title": "Sex by Age",
    "simple_table_title": "Sex by Age",
    "universe": "Total population",
    "topics": ["age", "sex"],
    "tables_in_one_yr": ["acs2023_1yr", "acs2022_1yr", ...],
    "tables_in_three_yr": ["acs2013_3yr", ...],
    "tables_in_five_yr": ["acs2023_5yr", "acs2022_5yr", ...]
}
```

#### Table Search
```
GET /2.1/full-text/search

Query Parameters:
  - q: Search query (required)
  - limit: Max results (optional, default: 1000)

Example:
  /2.1/full-text/search?q=income&limit=20

Response:
{
    "results": [
        {
            "table_id": "B19013",
            "table_title": "Median Household Income in the Past 12 Months",
            "topics": ["income"],
            "simple_table_title": "Median Household Income"
        },
        ...
    ]
}
```

#### Data Download
```
GET /1.0/data/download/latest

Query Parameters:
  - table_ids: Comma-separated table codes (required)
  - geo_ids: Comma-separated geography IDs (required)
  - format: Output format (csv, json, excel, geojson, kml, shp)

Example:
  /1.0/data/download/latest?table_ids=B01001&geo_ids=04000US*&format=csv

Response: File download in requested format
```

---

## Development Guide

### Local Setup

**Prerequisites:**
- Python 3.11+
- Node.js 16+
- Redis (optional, recommended)
- Docker (optional)

**Steps:**

```bash
# 1. Clone repository
git clone https://github.com/censusreporter/censusreporter.git
cd censusreporter

# 2. Create virtual environment
python3.11 -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# 3. Install Python dependencies
pip install -r requirements.txt

# 4. Install Node dependencies
npm install

# 5. Set environment variables
export DJANGO_SETTINGS_MODULE=config.dev.settings
export PYTHONPATH=$PWD/censusreporter

# 6. Build frontend assets
npm start  # Development mode with hot reload
# OR
npm run build  # Production build

# 7. Run development server
python manage.py runserver

# Navigate to http://localhost:8000
```

### Development with Docker

```bash
# Build and run with docker-compose
docker-compose up

# Run migrations (if needed)
docker-compose exec web python manage.py migrate

# Collect static files
docker-compose exec web python manage.py collectstatic --noinput
```

### Frontend Development

**Watch Mode:**
```bash
npm start
# Parcel watches js-src/ and rebuilds on changes
# Hot module replacement for faster development
```

**File Locations:**
- Source: `js-src/`
- Output: `censusreporter/apps/census/static/js/aggregate.js`

**Adding New JavaScript:**
1. Create file in `js-src/`
2. Import in `js-src/app.js`
3. Build with `npm run build`

### Backend Development

**Adding New Views:**

```python
# censusreporter/apps/census/views.py

from django.views.generic import TemplateView
from django.views.decorators.cache import cache_page
from django.utils.decorators import method_decorator

@method_decorator(cache_page(STANDARD_CACHE_TIME), name='dispatch')
class MyNewView(TemplateView):
    template_name = 'my_template.html'

    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        # Add your data
        return context
```

**Adding URL Patterns:**

```python
# censusreporter/apps/census/urls.py

from .views import MyNewView

urlpatterns = [
    # ... existing patterns
    path('my-page/', MyNewView.as_view(), name='my_page'),
]
```

**Creating Templates:**

```html
<!-- censusreporter/apps/census/templates/my_template.html -->

{% extends '_base.html' %}
{% load static %}

{% block head_title %}My Page - {{ block.super }}{% endblock %}

{% block content %}
<article>
    <header>
        <h1>My Page</h1>
    </header>

    <section>
        <!-- Your content -->
    </section>
</article>
{% endblock %}
```

### Management Commands

**Create New Command:**

```python
# censusreporter/apps/census/management/commands/my_command.py

from django.core.management.base import BaseCommand

class Command(BaseCommand):
    help = 'Description of what this command does'

    def add_arguments(self, parser):
        parser.add_argument('--option', type=str, help='Help text')

    def handle(self, *args, **options):
        self.stdout.write('Doing something...')
        # Your logic here
        self.stdout.write(self.style.SUCCESS('Done!'))
```

**Run Command:**
```bash
python manage.py my_command --option value
```

### Testing

**Run Tests:**
```bash
# All tests
python manage.py test

# Specific app
python manage.py test censusreporter.apps.census

# Specific test file
python manage.py test censusreporter.apps.census.tests.test_views
```

**Code Coverage:**
```bash
coverage run --source='.' manage.py test
coverage report
coverage html  # Generate HTML report
```

---

## Performance Optimization

### Caching Strategy

**Three-Tier Architecture:**

1. **API Response Cache (Redis)**
   - **Duration:** Never expires
   - **Scope:** All Census API requests
   - **Implementation:** requests-cache library
   - **Benefit:** Eliminates redundant API calls
   - **Storage:** Redis (preferred) or filesystem

2. **View Cache (Redis/Filesystem)**
   - **Duration:** 1 week (STANDARD_CACHE_TIME)
   - **Scope:** Most view responses
   - **Implementation:** @cache_page decorator
   - **Benefit:** Skip Django processing for repeated requests
   - **Invalidation:** Time-based only (no manual clearing needed)

3. **Pre-computed Profiles (S3)**
   - **Duration:** Permanent
   - **Scope:** Popular geographies
   - **Implementation:** Batch generation script
   - **Benefit:** Instant page loads, no computation
   - **Update:** Manual regeneration when ACS data updates

### S3 Pre-computation

**Generation Script:**
```bash
# Generate profile JSON for geography
python manage.py generate_profile 16000US5367000 acs2023_5yr

# Batch generate for all places
python manage.py batch_generate_profiles --sumlevel=160 --release=acs2023_5yr
```

**Upload to S3:**
```python
import boto
from boto.s3.key import Key

# Connect to S3
conn = boto.connect_s3()
bucket = conn.get_bucket('embed.censusreporter.org')

# Upload profile
key = Key(bucket)
key.key = '1.0/data/profiles/ACS_2023_5-year/16000US5367000.json'
key.set_metadata('Content-Type', 'application/json')
key.set_contents_from_string(json.dumps(profile_data))
key.set_acl('public-read')
```

**Benefits:**
- 10x faster page loads for cached profiles
- Reduced API calls
- Lower server CPU usage
- Better user experience

### Database-Free Architecture

**Traditional Approach (Not Used):**
```
User Request → Django → PostgreSQL → Census API → Cache
                         ↓
                    Store in DB
                         ↓
                    Retrieve from DB
                         ↓
                    Return to User
```

**Census Reporter Approach:**
```
User Request → Django → Cache (Redis) → Census API
                         ↓
                    Return to User
```

**Benefits:**
- Simpler architecture
- No database maintenance
- Easier scaling (stateless)
- Always fresh data (from authoritative source)
- No ETL pipelines needed

**Tradeoffs:**
- Dependent on external API
- Can't do complex queries (rely on API capabilities)
- No offline mode

### CSRF Exemption for Caching

**Recent Change (Commit 792a8a3):**

Disabled CSRF protection on cached views to improve CDN cache hit rates.

**Reasoning:**
- Most views are read-only (GET requests)
- No user authentication or state modification
- Cloudflare CDN can't cache pages with CSRF tokens (unique per user)
- Dramatically improves cache efficiency

**Implementation:**
```python
from django.views.decorators.csrf import csrf_exempt

@method_decorator(csrf_exempt, name='dispatch')
@method_decorator(cache_page(STANDARD_CACHE_TIME), name='dispatch')
class GeographyDetailView(TemplateView):
    ...
```

**Security:**
- No POST/PUT/DELETE on exempted views
- User geography upload still protected
- Admin interface still uses CSRF

### Frontend Performance

**Asset Optimization:**
- **Parcel bundling** - Combines multiple files
- **Minification** - Removes whitespace, shortens variables
- **WhiteNoise compression** - Gzip/Brotli compression
- **Long cache headers** - 1 year max-age
- **Versioned filenames** - Bust cache on updates

**JavaScript Loading:**
- **Defer non-critical scripts** - Don't block page render
- **Lazy load maps** - Only load when tab activated
- **Debounce autocomplete** - Reduce API calls

**Image Optimization:**
- **Appropriately sized** - No massive images scaled down
- **Compressed** - Use tools like ImageOptim
- **SVG for charts** - Vector graphics scale perfectly

### Monitoring & Profiling

**New Relic Insights:**
- Slow transaction detection
- Database query analysis (N/A here)
- External service timing (Census API)
- Error rate tracking

**StatsD Metrics:**
```python
# Example metrics sent
censusreporter.request.profile_page: 1|c
censusreporter.timing.api_call: 234|ms
censusreporter.cache.hit: 1|c
censusreporter.cache.miss: 1|c
```

**Django Debug Toolbar (Dev Only):**
```python
# config/dev/settings.py
INSTALLED_APPS += ['debug_toolbar']
MIDDLEWARE += ['debug_toolbar.middleware.DebugToolbarMiddleware']
```

Shows:
- SQL queries (minimal in this app)
- Template rendering time
- Cache hits/misses
- Request/response headers

---

## Conclusion

Census Reporter represents a sophisticated approach to data democratization, combining:

1. **Smart Architecture** - Stateless, cache-heavy, API-driven
2. **User-Centric Design** - Journalists can find and understand data quickly
3. **Technical Excellence** - Modern Python/JavaScript, containerized, monitored
4. **Data Integrity** - Direct from authoritative source, with error margins
5. **Extensibility** - Easy to add new visualizations, geographies, or features

The project successfully achieves its mission of making Census data accessible, proving that thoughtful engineering can transform complex datasets into actionable insights for public benefit.

---

## Additional Resources

- **Live Site:** https://censusreporter.org
- **GitHub:** https://github.com/censusreporter/censusreporter
- **API Docs:** https://github.com/censusreporter/census-api
- **About:** https://censusreporter.org/about/
- **Examples:** https://censusreporter.org/examples/

---

*This analysis was conducted on November 16, 2025, examining the codebase at commit 1479220.*
