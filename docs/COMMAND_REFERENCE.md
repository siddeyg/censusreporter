# Census Reporter Command Reference

**Last Updated:** November 16, 2025

---

## Table of Contents

1. [Django Management Commands](#django-management-commands)
2. [Development Commands](#development-commands)
3. [Deployment Commands](#deployment-commands)
4. [Data Management Commands](#data-management-commands)
5. [Docker Commands](#docker-commands)
6. [Frontend Build Commands](#frontend-build-commands)
7. [Utility Scripts](#utility-scripts)

---

## Django Management Commands

All Django commands are run with: `python manage.py <command>`

### runserver

**Purpose:** Start development server

**Usage:**
```bash
python manage.py runserver [address:port]
```

**Examples:**
```bash
# Default (http://127.0.0.1:8000)
python manage.py runserver

# Custom port
python manage.py runserver 8080

# Listen on all interfaces
python manage.py runserver 0.0.0.0:8000

# With specific settings
DJANGO_SETTINGS_MODULE=config.dev.settings python manage.py runserver
```

**Options:**
- `--noreload` - Disable auto-reloader
- `--nothreading` - Disable threading
- `--insecure` - Serve static files even if DEBUG=False

**Use Cases:**
- Local development
- Testing changes
- Debugging

**Notes:**
- DO NOT use in production
- Auto-reloads on code changes
- Serves static files in development

---

### shell

**Purpose:** Interactive Python shell with Django environment

**Usage:**
```bash
python manage.py shell
```

**Examples:**
```bash
# Standard shell
python manage.py shell

# IPython shell (if installed)
python manage.py shell -i ipython

# Execute Python code
python manage.py shell -c "from census.profile import geo_profile; print(geo_profile('01000US', 'latest'))"
```

**Common Tasks:**

**Test API client:**
```python
from census.profile import ApiClient

client = ApiClient()
data = client.get_geoid_data('16000US5367000')
print(data)
```

**Generate profile manually:**
```python
from census.profile import geo_profile

profile = geo_profile('16000US5367000', 'acs2023_5yr')
print(profile.keys())
```

**Test RPN calculations:**
```python
from census.profile import RPN

calculator = RPN()
result = calculator.calculate('10 20 +')  # Returns 30
```

**Check cache:**
```python
from django.core.cache import cache

# Get cache key
key = 'some_cache_key'
value = cache.get(key)
print(value)

# Set cache value
cache.set('test', 'hello', 3600)

# Clear cache
cache.clear()
```

---

### collectstatic

**Purpose:** Collect static files from all apps into STATIC_ROOT

**Usage:**
```bash
python manage.py collectstatic [options]
```

**Examples:**
```bash
# Interactive mode (asks for confirmation)
python manage.py collectstatic

# Non-interactive (for scripts/Docker)
python manage.py collectstatic --noinput

# Clear existing files first
python manage.py collectstatic --clear --noinput

# Dry run (show what would be collected)
python manage.py collectstatic --dry-run

# Ignore specific patterns
python manage.py collectstatic --ignore='*.scss' --ignore='*.map'
```

**Options:**
- `--noinput` - No confirmation prompt
- `--clear` - Delete existing files first
- `--link` - Create symlinks instead of copying
- `--dry-run` - Show actions without executing
- `--ignore PATTERN` - Ignore files matching pattern

**Use Cases:**
- Before deployment
- After updating static files
- In Docker builds

**Output Location:**
```bash
# Defined in settings.py
STATIC_ROOT = '/app/staticfiles'

# Files collected from:
# - censusreporter/apps/census/static/
# - Django admin static files
# - Third-party app static files
```

**With WhiteNoise:**
- Also creates compressed versions (.gz, .br)
- Adds hash to filenames for cache busting
- Example: `style.css` → `style.a3f5b2c.css`

---

### migrate

**Purpose:** Apply database migrations

**Usage:**
```bash
python manage.py migrate [app] [migration]
```

**Examples:**
```bash
# Apply all migrations
python manage.py migrate

# Apply migrations for specific app
python manage.py migrate census

# Migrate to specific migration
python manage.py migrate census 0001

# Show migration plan without applying
python manage.py migrate --plan

# Fake migration (mark as applied without running)
python manage.py migrate census 0001 --fake
```

**Options:**
- `--fake` - Mark migration as applied without running
- `--fake-initial` - Fake initial migration if tables exist
- `--plan` - Show migration plan
- `--run-syncdb` - Create tables for apps without migrations

**Note:** Census Reporter has minimal database usage (no custom models), so this command is rarely needed.

---

### makemigrations

**Purpose:** Create new migrations based on model changes

**Usage:**
```bash
python manage.py makemigrations [app]
```

**Examples:**
```bash
# Create migrations for all apps
python manage.py makemigrations

# For specific app
python manage.py makemigrations census

# Dry run
python manage.py makemigrations --dry-run

# Name the migration
python manage.py makemigrations --name add_user_field

# Empty migration (for data migrations)
python manage.py makemigrations --empty census
```

**Note:** Census Reporter has no database models, so this is rarely used.

---

### test

**Purpose:** Run tests

**Usage:**
```bash
python manage.py test [app.tests.test_module.TestClass.test_method]
```

**Examples:**
```bash
# Run all tests
python manage.py test

# Run tests for specific app
python manage.py test census

# Run specific test module
python manage.py test census.tests.test_views

# Run specific test class
python manage.py test census.tests.test_views.GeographyDetailViewTest

# Run specific test method
python manage.py test census.tests.test_views.GeographyDetailViewTest.test_valid_geoid

# Keep test database
python manage.py test --keepdb

# Run in parallel
python manage.py test --parallel 4

# Show verbose output
python manage.py test --verbosity 2
```

**Options:**
- `--keepdb` - Preserve test database
- `--parallel N` - Run tests in N parallel processes
- `--failfast` - Stop on first failure
- `--verbosity N` - Verbosity level (0-3)
- `--pattern PATTERN` - Test file pattern

**With Coverage:**
```bash
# Install coverage
pip install coverage

# Run with coverage
coverage run --source='.' manage.py test

# Generate report
coverage report

# HTML report
coverage html
open htmlcov/index.html
```

---

### check

**Purpose:** Check for common problems

**Usage:**
```bash
python manage.py check [options]
```

**Examples:**
```bash
# Check all
python manage.py check

# Check specific tags
python manage.py check --tag models
python manage.py check --tag security
python manage.py check --tag compatibility

# Fail on warnings
python manage.py check --fail-level WARNING

# Deploy checks (stricter)
python manage.py check --deploy
```

**Common Checks:**
- Security issues
- Model problems
- URL configuration
- Settings errors
- Template syntax

**Use in CI/CD:**
```bash
#!/bin/bash
python manage.py check --deploy --fail-level WARNING
if [ $? -ne 0 ]; then
    echo "Django checks failed"
    exit 1
fi
```

---

### dbshell

**Purpose:** Open database shell

**Usage:**
```bash
python manage.py dbshell
```

**Note:** Not applicable for Census Reporter (no database)

---

### flush

**Purpose:** Remove all data from database

**Usage:**
```bash
python manage.py flush
```

**Note:** Not applicable for Census Reporter (no database)

---

## Development Commands

### Start Development Environment

**Full Stack:**
```bash
#!/bin/bash
# setup-dev.sh

# Set environment variables
export DJANGO_SETTINGS_MODULE=config.dev.settings
export PYTHONPATH=$PWD/censusreporter

# Start Redis (if installed locally)
redis-server &

# Start frontend build watch
npm start &

# Start Django dev server
python manage.py runserver
```

**Usage:**
```bash
chmod +x setup-dev.sh
./setup-dev.sh
```

---

### Reset Development Environment

**Clean and Reinstall:**
```bash
#!/bin/bash
# reset-dev.sh

# Remove virtual environment
rm -rf venv

# Remove node modules
rm -rf node_modules

# Remove compiled frontend
rm -rf censusreporter/apps/census/static/js/aggregate.js*

# Remove cache
rm -rf /tmp/censusreporter_cache

# Recreate virtual environment
python3.11 -m venv venv
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt
npm install

# Rebuild frontend
npm run build

echo "Development environment reset complete"
```

---

### Code Formatting

**Python (Black):**
```bash
# Install Black
pip install black

# Format all Python files
black censusreporter/

# Check without modifying
black --check censusreporter/

# Show diff
black --diff censusreporter/
```

**JavaScript (ESLint):**
```bash
# Install ESLint
npm install eslint --save-dev

# Run linter
npm run lint

# Fix auto-fixable issues
npm run lint -- --fix
```

---

## Deployment Commands

### Build Production Docker Image

**Command:**
```bash
docker build -t censusreporter:latest .
```

**With Build Args:**
```bash
docker build \
    --build-arg PYTHON_VERSION=3.11 \
    --build-arg NODE_VERSION=18 \
    -t censusreporter:v2.0 \
    .
```

**Multi-platform:**
```bash
docker buildx build \
    --platform linux/amd64,linux/arm64 \
    -t censusreporter:latest \
    --push \
    .
```

---

### Run Production Container

**Basic:**
```bash
docker run -d \
    --name censusreporter \
    -p 8000:8000 \
    -e DJANGO_SETTINGS_MODULE=config.prod.settings \
    censusreporter:latest
```

**With Environment File:**
```bash
# Create .env file
cat > .env <<EOF
DJANGO_SETTINGS_MODULE=config.prod.settings
REDIS_URL=redis://redis:6379
AWS_ACCESS_KEY_ID=xxx
AWS_SECRET_ACCESS_KEY=yyy
SECRET_KEY=your-secret-key
EOF

# Run with env file
docker run -d \
    --name censusreporter \
    -p 8000:8000 \
    --env-file .env \
    censusreporter:latest
```

**With Volume Mounts:**
```bash
docker run -d \
    --name censusreporter \
    -p 8000:8000 \
    -v /var/log/censusreporter:/app/logs \
    -v /var/cache/censusreporter:/tmp/censusreporter_cache \
    -e DJANGO_SETTINGS_MODULE=config.prod.settings \
    censusreporter:latest
```

---

### Docker Compose

**Start Services:**
```bash
# Start in foreground
docker-compose up

# Start in background
docker-compose up -d

# Rebuild images
docker-compose up --build

# Specific service
docker-compose up web
```

**Stop Services:**
```bash
# Stop containers
docker-compose stop

# Stop and remove
docker-compose down

# Remove volumes too
docker-compose down -v
```

**View Logs:**
```bash
# All services
docker-compose logs

# Follow logs
docker-compose logs -f

# Specific service
docker-compose logs web

# Last 100 lines
docker-compose logs --tail=100
```

**Execute Commands:**
```bash
# Shell in web container
docker-compose exec web bash

# Django shell
docker-compose exec web python manage.py shell

# Run management command
docker-compose exec web python manage.py check
```

---

### Health Checks

**Manual Check:**
```bash
curl http://localhost:8000/healthcheck
```

**Automated Check:**
```bash
#!/bin/bash
# health-check.sh

HEALTHCHECK_URL="http://localhost:8000/healthcheck"
MAX_ATTEMPTS=30
ATTEMPT=0

while [ $ATTEMPT -lt $MAX_ATTEMPTS ]; do
    if curl -f -s $HEALTHCHECK_URL > /dev/null; then
        echo "Service is healthy"
        exit 0
    fi

    ATTEMPT=$((ATTEMPT + 1))
    echo "Attempt $ATTEMPT/$MAX_ATTEMPTS failed, retrying in 2s..."
    sleep 2
done

echo "Service failed to become healthy"
exit 1
```

---

## Data Management Commands

### Generate Profile

**Custom Management Command (Example):**

Create file: `censusreporter/apps/census/management/commands/generate_profile.py`

```python
from django.core.management.base import BaseCommand
from census.profile import geo_profile
import json

class Command(BaseCommand):
    help = 'Generate profile JSON for a geography'

    def add_arguments(self, parser):
        parser.add_argument('geoid', type=str, help='Geography ID')
        parser.add_argument('release', type=str, help='ACS release')
        parser.add_argument(
            '--output',
            type=str,
            help='Output file path',
            default=None
        )

    def handle(self, *args, **options):
        geoid = options['geoid']
        release = options['release']
        output = options['output']

        self.stdout.write(f'Generating profile for {geoid}...')

        profile = geo_profile(geoid, release)

        if output:
            with open(output, 'w') as f:
                json.dump(profile, f, indent=2)
            self.stdout.write(
                self.style.SUCCESS(f'Saved to {output}')
            )
        else:
            print(json.dumps(profile, indent=2))
```

**Usage:**
```bash
# Generate and print to console
python manage.py generate_profile 16000US5367000 acs2023_5yr

# Save to file
python manage.py generate_profile \
    16000US5367000 \
    acs2023_5yr \
    --output spokane_profile.json
```

---

### Batch Generate Profiles

**Custom Management Command (Example):**

```python
# censusreporter/apps/census/management/commands/batch_generate.py

from django.core.management.base import BaseCommand
from census.profile import geo_profile, ApiClient
import json
import boto
from boto.s3.key import Key

class Command(BaseCommand):
    help = 'Batch generate profiles and upload to S3'

    def add_arguments(self, parser):
        parser.add_argument('--sumlevel', type=str, help='Summary level')
        parser.add_argument('--release', type=str, default='latest')
        parser.add_argument('--limit', type=int, default=None)
        parser.add_argument('--upload-s3', action='store_true')

    def handle(self, *args, **options):
        sumlevel = options['sumlevel']
        release = options['release']
        limit = options['limit']
        upload_s3 = options['upload_s3']

        # Get list of geographies (simplified)
        client = ApiClient()
        # ... fetch geographies for sumlevel ...

        geoids = [...]  # List of geography IDs

        if limit:
            geoids = geoids[:limit]

        for i, geoid in enumerate(geoids):
            self.stdout.write(f'{i+1}/{len(geoids)}: {geoid}')

            try:
                profile = geo_profile(geoid, release)

                if upload_s3:
                    self.upload_to_s3(geoid, release, profile)

            except Exception as e:
                self.stderr.write(f'Error: {e}')

    def upload_to_s3(self, geoid, release, profile):
        conn = boto.connect_s3()
        bucket = conn.get_bucket('embed.censusreporter.org')

        key = Key(bucket)
        key.key = f'1.0/data/profiles/{release}/{geoid}.json'
        key.set_metadata('Content-Type', 'application/json')
        key.set_contents_from_string(json.dumps(profile))
        key.set_acl('public-read')
```

**Usage:**
```bash
# Generate profiles for all places (sumlevel 160)
python manage.py batch_generate --sumlevel=160 --release=acs2023_5yr

# Generate first 100 and upload to S3
python manage.py batch_generate \
    --sumlevel=160 \
    --release=acs2023_5yr \
    --limit=100 \
    --upload-s3
```

---

### Clear Cache

**Django Cache:**
```python
# In Django shell
from django.core.cache import cache
cache.clear()
```

**Redis:**
```bash
# Connect to Redis
redis-cli

# Clear all keys
FLUSHALL

# Clear specific database
SELECT 0
FLUSHDB

# Delete pattern
KEYS api:* | xargs redis-cli DEL
```

**Filesystem Cache:**
```bash
rm -rf /tmp/censusreporter_cache/*
```

---

## Frontend Build Commands

### Development Build (Watch Mode)

**Command:**
```bash
npm start
```

**What it does:**
- Watches `js-src/` for changes
- Rebuilds on file save
- Hot module replacement
- Source maps for debugging
- Starts dev server

**Output:**
```
Server running at http://localhost:1234
✨ Built in 1.2s
```

---

### Production Build

**Command:**
```bash
npm run build
```

**What it does:**
- Minifies JavaScript
- Removes dead code
- Optimizes bundles
- No source maps
- Optimized for size

**Output:**
```
censusreporter/apps/census/static/js/aggregate.js
Bundle size: 1.6 MB
```

**Environment-specific:**
```bash
# Production
NODE_ENV=production npm run build

# Development
NODE_ENV=development npm run build
```

---

### Clean Build

**Command:**
```bash
npm run clean
```

**Or manually:**
```bash
rm -rf censusreporter/apps/census/static/js/aggregate.js*
rm -rf .parcel-cache
rm -rf dist
```

---

### Install Dependencies

**Initial Install:**
```bash
npm install
```

**Update Dependencies:**
```bash
# Update to latest versions (respecting semver)
npm update

# Update specific package
npm update mapbox-gl

# Install new package
npm install --save leaflet

# Install dev dependency
npm install --save-dev eslint
```

**Check for Outdated:**
```bash
npm outdated
```

---

### Lint JavaScript

**Command:**
```bash
npm run lint
```

**Auto-fix:**
```bash
npm run lint -- --fix
```

**Configure ESLint:**
```json
// .eslintrc.json
{
  "extends": "airbnb-base",
  "env": {
    "browser": true,
    "es6": true
  },
  "rules": {
    "no-console": "warn",
    "indent": ["error", 2]
  }
}
```

---

## Utility Scripts

### Import Geography Data

**Example Script:**
```bash
#!/bin/bash
# import-geographies.sh

# Download Tiger shapefiles
wget https://www2.census.gov/geo/tiger/TIGER2023/PLACE/tl_2023_us_place.zip

# Unzip
unzip tl_2023_us_place.zip -d tiger_places

# Process with Python script
python bin/import_places.py tiger_places/tl_2023_us_place.shp
```

---

### Backup S3 Profiles

**Command:**
```bash
#!/bin/bash
# backup-s3.sh

# Install AWS CLI
pip install awscli

# Configure credentials
aws configure

# Sync S3 bucket to local
aws s3 sync \
    s3://embed.censusreporter.org/1.0/data/profiles/ \
    ./backups/profiles/ \
    --exclude "*" \
    --include "ACS_2023_5-year/*"

echo "Backup complete: $(du -sh ./backups/profiles/)"
```

---

### Monitor Logs

**Docker Logs:**
```bash
# Follow logs
docker logs -f censusreporter

# Last 100 lines
docker logs --tail=100 censusreporter

# Since timestamp
docker logs --since 2025-11-16T10:00:00 censusreporter

# Filter for errors
docker logs censusreporter 2>&1 | grep ERROR
```

**System Logs:**
```bash
# Django logs (if logging to file)
tail -f /var/log/censusreporter/django.log

# Nginx logs
tail -f /var/log/nginx/access.log
tail -f /var/log/nginx/error.log

# System logs
journalctl -u censusreporter -f
```

---

### Performance Testing

**Load Test with Apache Bench:**
```bash
# Install
apt-get install apache2-utils

# Test homepage
ab -n 1000 -c 10 http://localhost:8000/

# Test profile page
ab -n 100 -c 5 http://localhost:8000/profiles/16000US5367000-spokane-wa/

# With keep-alive
ab -n 1000 -c 10 -k http://localhost:8000/
```

**Load Test with wrk:**
```bash
# Install
apt-get install wrk

# Test for 30 seconds, 10 threads, 100 connections
wrk -t10 -c100 -d30s http://localhost:8000/

# With custom script
wrk -t10 -c100 -d30s -s script.lua http://localhost:8000/
```

---

## Troubleshooting Commands

### Check Service Status

```bash
# Docker container
docker ps | grep censusreporter

# Redis
redis-cli ping

# Django
curl http://localhost:8000/healthcheck

# Process
ps aux | grep gunicorn
```

---

### Debug Database Connections

Not applicable (no database)

---

### Debug Cache Issues

```bash
# Redis info
redis-cli INFO

# Check memory
redis-cli INFO memory

# Monitor commands
redis-cli MONITOR

# Check specific key
redis-cli GET "api:some_key_hash"

# Count keys by pattern
redis-cli KEYS "api:*" | wc -l
```

---

### Debug Static Files

```bash
# Check collectstatic output
python manage.py collectstatic --dry-run -v 2

# List collected files
ls -lah staticfiles/

# Check WhiteNoise compression
ls -lah staticfiles/**/*.gz
ls -lah staticfiles/**/*.br

# Test static file serving
curl -I http://localhost:8000/static/css/main.css
```

---

### Profile Performance

**Django Debug Toolbar:**
```python
# Install
pip install django-debug-toolbar

# Add to settings (dev only)
INSTALLED_APPS += ['debug_toolbar']
MIDDLEWARE += ['debug_toolbar.middleware.DebugToolbarMiddleware']
INTERNAL_IPS = ['127.0.0.1']

# Add to URLs
import debug_toolbar
urlpatterns += [path('__debug__/', include(debug_toolbar.urls))]
```

**Python Profiling:**
```bash
# Profile a view
python -m cProfile -o profile.stats manage.py shell -c "
from census.views import GeographyDetailView
# ... test view ...
"

# Analyze profile
python -m pstats profile.stats
> sort cumulative
> stats 20
```

---

## Environment Variables Reference

### Required

```bash
DJANGO_SETTINGS_MODULE=config.prod.settings
PYTHONPATH=/app/censusreporter
```

### Optional

```bash
# Redis
REDIS_URL=redis://localhost:6379

# AWS S3
AWS_ACCESS_KEY_ID=your_key
AWS_SECRET_ACCESS_KEY=your_secret

# Census API
CENSUSREPORTER_API_URL=https://api.censusreporter.org

# Security
SECRET_KEY=your-secret-key-change-in-production
ALLOWED_HOSTS=censusreporter.org,www.censusreporter.org

# SEO
BLOCK_ROBOTS=False

# Monitoring
NEW_RELIC_LICENSE_KEY=your_key
NEW_RELIC_APP_NAME=Census Reporter

# Debug
DEBUG=False
```

---

## Conclusion

This command reference provides comprehensive examples for all common Census Reporter operations. For additional help:

- Check `python manage.py <command> --help`
- Review Django documentation
- See other documentation files in this directory

---

*Last updated: November 16, 2025*
