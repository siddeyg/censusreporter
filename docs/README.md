# Census Reporter Documentation

Welcome to the comprehensive documentation for the Census Reporter project.

## Quick Links

- **[Documentation Index](INDEX.md)** - Start here for a complete overview
- **[Command Reference](COMMAND_REFERENCE.md)** - All commands with usage examples
- **[German Article](ARTIKEL_DE.md)** - 2000-word technical analysis in German

## Documentation Files

### Main Analysis Document

**[../claude.md](../claude.md)** - Comprehensive project analysis (main document)
- Executive summary
- Technology stack
- Architecture and components
- Core functionality
- Key features
- Data flow
- Deployment guide
- API reference
- Development guide
- Performance optimization

### Detailed Documentation

**[INDEX.md](INDEX.md)** - Documentation index and navigation guide
- Documentation structure
- Quick start guides
- Documentation by role (Frontend, Backend, DevOps, Data Science)
- Component overview
- Key concepts
- Common tasks
- Troubleshooting
- External resources

**[COMMAND_REFERENCE.md](COMMAND_REFERENCE.md)** - Command-line reference
- Django management commands
- Development commands
- Deployment commands
- Data management commands
- Docker commands
- Frontend build commands
- Utility scripts
- Environment variables

**[ARTIKEL_DE.md](ARTIKEL_DE.md)** - German technical article
- Project overview and mission
- Architectural principles
- Technology stack analysis
- Core functionality deep dive
- User experience design
- Performance optimization
- Lessons learned
- ~2,100 words in German

## What is Census Reporter?

Census Reporter is an open-source Django web application that makes United States Census data accessible to journalists, researchers, and the general public. It transforms complex American Community Survey (ACS) data into intuitive visualizations and contextual comparisons.

### Key Features

- **Geography Profiles** - Complete demographic, economic, and social data for any US geography
- **Data Comparisons** - Side-by-side comparisons with table, map, and distribution views
- **Interactive Charts** - D3.js-powered visualizations with embedding support
- **Smart Search** - Find geographies by name, address, or ZIP code
- **Embeddable Widgets** - Share charts in news articles
- **Educational Content** - Topics pages explaining Census concepts

### Technical Highlights

- **No Database** - Fully API-driven, stateless architecture
- **Aggressive Caching** - Three-tier caching (Redis, View Cache, S3)
- **Modern Stack** - Python 3.11, Django 5.1.5, Parcel 2.13.3
- **Container-Ready** - Docker-based deployment
- **Performance-Optimized** - CDN-friendly, pre-computed profiles

## Getting Started

### For Developers

```bash
# Clone and setup
git clone https://github.com/censusreporter/censusreporter.git
cd censusreporter
python3.11 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
npm install

# Run development server
export DJANGO_SETTINGS_MODULE=config.dev.settings
export PYTHONPATH=$PWD/censusreporter
npm start &
python manage.py runserver
```

See [INDEX.md](INDEX.md#quick-start) for detailed instructions.

### For DevOps

```bash
# Docker deployment
docker build -t censusreporter:latest .
docker run -d -p 8000:8000 \
    -e DJANGO_SETTINGS_MODULE=config.prod.settings \
    censusreporter:latest
```

See [COMMAND_REFERENCE.md](COMMAND_REFERENCE.md#deployment-commands) for complete deployment guide.

## Documentation Structure

```
docs/
├── README.md              # This file - Documentation overview
├── INDEX.md               # Main documentation index
├── COMMAND_REFERENCE.md   # CLI commands and examples
└── ARTIKEL_DE.md          # German technical article

../claude.md               # Main analysis document (project root)
```

## Who Should Read What?

### 👩‍💻 Frontend Developers
Start with [INDEX.md - Frontend Developers](INDEX.md#frontend-developers)
- Frontend development workflow
- JavaScript component architecture
- Chart rendering system
- Build configuration

### 👨‍💻 Backend Developers
Start with [INDEX.md - Backend Developers](INDEX.md#backend-developers)
- Django view development
- Profile generation logic
- API client implementation
- Caching strategies

### 🚀 DevOps Engineers
Start with [INDEX.md - DevOps Engineers](INDEX.md#devops-engineers)
- Docker deployment
- Environment configuration
- Monitoring setup
- Performance tuning

### 📊 Data Scientists
Start with [INDEX.md - Data Scientists](INDEX.md#data-scientists)
- ACS table structure
- Geography hierarchies
- Margin of error calculations
- Data export formats

### 📰 Journalists / End Users
Visit the live site: https://censusreporter.org
- Examples: https://censusreporter.org/examples/
- Glossary: https://censusreporter.org/glossary/
- Topics: https://censusreporter.org/topics/

## Key Concepts

### Geography Identifiers

Census Reporter uses standardized geography IDs:

```
Format: {sumlevel}00US{identifier}

Examples:
01000US              → United States
04000US53            → Washington State
16000US5367000       → Spokane, WA (city)
14000US53063000100   → Census Tract 1
```

### ACS Releases

- **1-year estimates**: Most current, large geographies (65K+ pop)
- **5-year estimates**: Most reliable, all geographies
- **"Latest"**: Automatically selects best release for geography

### Caching Strategy

1. **Redis API Cache** - Never expires, stores Census API responses
2. **View Cache** - 1 week, stores rendered HTML pages
3. **S3 Pre-computed** - Permanent, stores popular geography profiles

## Common Tasks

### Run Development Server

```bash
export DJANGO_SETTINGS_MODULE=config.dev.settings
export PYTHONPATH=$PWD/censusreporter
python manage.py runserver
```

### Build Frontend Assets

```bash
npm start      # Development with watch
npm run build  # Production build
```

### Deploy with Docker

```bash
docker-compose up -d
```

### Run Tests

```bash
python manage.py test
```

See [COMMAND_REFERENCE.md](COMMAND_REFERENCE.md) for detailed command examples.

## Project Statistics

- **Code:** 41 Python files, 26 JavaScript files
- **Templates:** 68 HTML files
- **Main Components:**
  - `views.py` - 1,079 lines (request handlers)
  - `profile.py` - 1,288 lines (data aggregation)
  - `charts.js` - 54 KB (visualization)
  - `comparisons.js` - 78 KB (comparison views)

## External Resources

- **Live Site:** https://censusreporter.org
- **GitHub:** https://github.com/censusreporter/censusreporter
- **API:** https://api.censusreporter.org
- **Census Bureau:** https://www.census.gov

## Contributing

This documentation was created through comprehensive code analysis. To update:

1. Make changes to relevant documentation files
2. Update INDEX.md if adding new files
3. Keep examples up-to-date with code changes
4. Ensure all links work correctly

## License

Census Reporter is open source under the MIT License.

## Questions?

- **GitHub Issues:** https://github.com/censusreporter/censusreporter/issues
- **Documentation:** This directory
- **Code Comments:** Throughout the codebase

---

**Last Updated:** November 16, 2025

*This documentation provides comprehensive technical information for developers, DevOps engineers, data scientists, and users working with Census Reporter.*
