# Census Reporter Documentation Index

**Version:** 1.0
**Last Updated:** November 16, 2025
**Project:** Census Reporter - Making Census Data Easy to Use

---

## Welcome

This documentation provides comprehensive technical information about the Census Reporter project, a Django-based web application that makes United States Census data accessible to journalists, researchers, and the general public.

---

## Documentation Structure

### 📋 Core Documentation

1. **[Architecture Guide](ARCHITECTURE.md)**
   - System design and components
   - Data flow diagrams
   - Technology stack overview
   - Caching strategy
   - Performance considerations

2. **[API Reference](API_REFERENCE.md)**
   - Internal URL patterns
   - External Census API endpoints
   - Request/response examples
   - Authentication and CORS
   - Data formats

3. **[Development Guide](DEVELOPMENT.md)**
   - Local setup instructions
   - Development workflow
   - Frontend development
   - Backend development
   - Testing procedures

4. **[Deployment Guide](DEPLOYMENT.md)**
   - Docker deployment
   - Environment variables
   - Production configuration
   - Static file handling
   - Monitoring and logging

5. **[Command Reference](COMMAND_REFERENCE.md)**
   - Django management commands
   - Usage examples
   - Common workflows
   - Troubleshooting

6. **[Data Model Documentation](DATA_MODEL.md)**
   - Profile structure
   - ACS table mappings
   - Geography identifiers
   - RPN calculations
   - Error margin handling

---

## Quick Start

### For Developers

```bash
# Clone repository
git clone https://github.com/censusreporter/censusreporter.git
cd censusreporter

# Setup environment
python3.11 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
npm install

# Run development server
export DJANGO_SETTINGS_MODULE=config.dev.settings
export PYTHONPATH=$PWD/censusreporter
npm start &  # Frontend build watch
python manage.py runserver
```

See [Development Guide](DEVELOPMENT.md) for details.

### For DevOps

```bash
# Build Docker image
docker build -t censusreporter:latest .

# Run with docker-compose
docker-compose up -d

# Check health
curl http://localhost:8000/healthcheck
```

See [Deployment Guide](DEPLOYMENT.md) for details.

### For Data Analysts

Explore the API endpoints to access Census data programmatically:

```bash
# Get profile data for Spokane, WA
curl 'https://api.censusreporter.org/1.0/geo/tiger2023/16000US5367000'

# Search for geographies
curl 'https://api.censusreporter.org/1.0/geo/search?q=spokane'

# Get table data
curl 'https://api.censusreporter.org/1.0/data/show/latest?table_ids=B01001&geo_ids=16000US5367000'
```

See [API Reference](API_REFERENCE.md) for details.

---

## Documentation by Role

### 👩‍💻 Frontend Developers

**Primary Documents:**
- [Development Guide](DEVELOPMENT.md) - Frontend development section
- [Architecture Guide](ARCHITECTURE.md) - JavaScript components
- [API Reference](API_REFERENCE.md) - AJAX endpoints

**Key Topics:**
- Parcel build system configuration
- Chart rendering with D3.js
- Map integration (Leaflet, Mapbox GL)
- Search and autocomplete
- Responsive design

**File Locations:**
- Source: `js-src/`
- Templates: `censusreporter/apps/census/templates/`
- Styles: `censusreporter/apps/census/static/css/`

### 👨‍💻 Backend Developers

**Primary Documents:**
- [Development Guide](DEVELOPMENT.md) - Backend development section
- [Architecture Guide](ARCHITECTURE.md) - Django components
- [Data Model Documentation](DATA_MODEL.md)
- [Command Reference](COMMAND_REFERENCE.md)

**Key Topics:**
- Django view development
- Profile generation logic
- API client implementation
- Caching strategies
- Template rendering

**File Locations:**
- Views: `censusreporter/apps/census/views.py`
- Profile logic: `censusreporter/apps/census/profile.py`
- Settings: `censusreporter/config/`

### 🚀 DevOps Engineers

**Primary Documents:**
- [Deployment Guide](DEPLOYMENT.md)
- [Architecture Guide](ARCHITECTURE.md) - Infrastructure section
- [Command Reference](COMMAND_REFERENCE.md)

**Key Topics:**
- Docker containerization
- Environment configuration
- Redis caching setup
- AWS S3 integration
- Monitoring with New Relic
- Static file serving with WhiteNoise

**File Locations:**
- `Dockerfile`
- `docker-compose.yml`
- `censusreporter/config/prod/settings.py`

### 📊 Data Scientists

**Primary Documents:**
- [Data Model Documentation](DATA_MODEL.md)
- [API Reference](API_REFERENCE.md)

**Key Topics:**
- ACS table structure
- Geography hierarchies
- Margin of error calculations
- RPN formula syntax
- Data export formats

**Useful Endpoints:**
- Profile API: `/profiles/{geoid}-{slug}/`
- Data API: `api.censusreporter.org/1.0/data/show/`
- Download: `api.censusreporter.org/1.0/data/download/`

---

## Component Overview

### Backend Components

| Component | File | Lines | Description |
|-----------|------|-------|-------------|
| Views | `views.py` | 1,079 | Request handlers |
| Profile Generator | `profile.py` | 1,288 | Data aggregation |
| URL Routing | `urls.py` | 150 | URL patterns |
| Utilities | `utils.py` | 300 | Helper functions |
| Topics | `topics.py` | 500 | CMS content |

### Frontend Components

| Component | File | Size | Description |
|-----------|------|------|-------------|
| Charts | `charts.js` | 54KB | D3.js chart rendering |
| Comparisons | `comparisons.js` | 78KB | Comparison views |
| Maps | `cr-leaflet.js` | 25KB | Leaflet integration |
| Search | `search.js` | 15KB | Autocomplete |

### Templates

| Category | Count | Description |
|----------|-------|-------------|
| Profile | 12 | Geography profile pages |
| Table | 8 | Table detail pages |
| Data | 6 | Comparison views |
| Topics | 15 | Educational content |
| Core | 27 | Base templates, partials |

---

## Key Concepts

### Geography Identifiers

Format: `{sumlevel}00US{identifier}`

Examples:
- `01000US` - United States
- `04000US53` - Washington State
- `05000US53063` - Spokane County
- `16000US5367000` - Spokane city
- `14000US53063000100` - Census Tract

See [Data Model Documentation](DATA_MODEL.md#geography-identifiers) for details.

### ACS Releases

- **1-year estimates**: Most current, large geographies only (65K+ population)
- **3-year estimates**: Discontinued after 2013
- **5-year estimates**: Most reliable, all geographies

See [Data Model Documentation](DATA_MODEL.md#acs-releases) for details.

### Caching Layers

1. **Redis API Cache** - Never expires, stores all Census API responses
2. **View Cache** - 1 week, stores rendered pages
3. **S3 Pre-computed** - Permanent, stores popular profiles

See [Architecture Guide](ARCHITECTURE.md#caching-strategy) for details.

---

## External Resources

### Official Links
- **Live Site:** https://censusreporter.org
- **API Base:** https://api.censusreporter.org
- **GitHub:** https://github.com/censusreporter/censusreporter
- **About Page:** https://censusreporter.org/about/

### Census Resources
- **Census Bureau:** https://www.census.gov
- **ACS Documentation:** https://www.census.gov/programs-surveys/acs/
- **Tiger Shapefiles:** https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.html

### Technology Documentation
- **Django 5.1:** https://docs.djangoproject.com/en/5.1/
- **D3.js:** https://d3js.org
- **Mapbox GL:** https://docs.mapbox.com/mapbox-gl-js/
- **Leaflet:** https://leafletjs.com
- **Parcel:** https://parceljs.org

---

## Common Tasks

### Adding a New View

1. Create view in `views.py`
2. Add URL pattern in `urls.py`
3. Create template in `templates/`
4. Add tests
5. Document in API reference

See: [Development Guide - Adding New Views](DEVELOPMENT.md#adding-new-views)

### Deploying to Production

1. Build frontend assets: `npm run build`
2. Collect static files: `python manage.py collectstatic`
3. Build Docker image: `docker build -t censusreporter:latest .`
4. Push to registry
5. Deploy to server
6. Verify health check

See: [Deployment Guide](DEPLOYMENT.md)

### Generating Pre-computed Profiles

1. Run generation script: `python manage.py generate_profile {geoid} {release}`
2. Upload to S3
3. Verify JSON structure
4. Test profile page load

See: [Command Reference - generate_profile](COMMAND_REFERENCE.md#generate_profile)

### Adding a New Chart Type

1. Add chart definition in profile generator
2. Implement rendering in `charts.js`
3. Add template partial
4. Test responsive behavior
5. Document chart data format

See: [Development Guide - Frontend Development](DEVELOPMENT.md#frontend-development)

---

## Troubleshooting

### Common Issues

**Issue: Profile page slow to load**
- Check if Redis is running
- Verify S3 pre-computed profile exists
- Check Census API response time
- Review New Relic traces

**Issue: Charts not rendering**
- Check browser console for errors
- Verify chart data structure
- Ensure D3.js loaded
- Test with simple chart first

**Issue: Search not working**
- Verify Census API connectivity
- Check CORS headers
- Test API endpoint directly
- Review typeahead configuration

**Issue: Static files not loading in production**
- Run `collectstatic` command
- Check WhiteNoise configuration
- Verify STATIC_ROOT setting
- Check file permissions

See detailed troubleshooting in respective guides.

---

## Contributing

### Code Style

**Python:**
- Follow PEP 8
- Use Black formatter
- Type hints encouraged
- Docstrings for public functions

**JavaScript:**
- Follow Airbnb style guide
- Use ESLint
- Prefer modern ES6+ syntax
- Comment complex logic

**Templates:**
- 2-space indentation
- Semantic HTML5
- Accessibility (ARIA labels)
- Mobile-first responsive

### Testing

Run tests before submitting:
```bash
python manage.py test
npm test
```

### Pull Requests

1. Create feature branch
2. Make changes with clear commits
3. Add tests
4. Update documentation
5. Submit PR with description

---

## Version History

### Current Version (2025)
- Django 5.1.5
- Python 3.11
- Parcel 2.13.3
- Mapbox GL 2.3.1
- Tiger 2023 geography

### Recent Changes
- CSRF exemption for better CDN caching
- Updated dependencies
- Security improvements
- Performance optimizations

---

## Support

### Getting Help

**For Users:**
- Check examples: https://censusreporter.org/examples/
- Read glossary: https://censusreporter.org/glossary/
- View topics: https://censusreporter.org/topics/

**For Developers:**
- GitHub Issues: https://github.com/censusreporter/censusreporter/issues
- Documentation: This directory
- Code comments: Throughout codebase

**For Data Questions:**
- Census Bureau: https://ask.census.gov
- ACS Documentation: https://www.census.gov/programs-surveys/acs/

---

## License

Census Reporter is open source under the MIT License. See LICENSE file for details.

---

*This documentation was generated on November 16, 2025. For the most current information, please check the live repository.*
