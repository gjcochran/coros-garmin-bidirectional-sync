# Coros to Garmin Connect Activity Sync

## Project Overview

Create a daily automated sync job that exports running activities from Coros and uploads them to Garmin Connect, allowing unified activity viewing in the superior Garmin Connect platform while continuing to use Garmin Edge for cycling and Coros watch for running.

## Architecture

-   **Runtime**: GitHub Actions (free tier, 2000 minutes/month)
-   **Schedule**: Daily at midnight UTC using cron: `0 0 * * *`
-   **Language**: Python
-   **Authentication**: GitHub Secrets for API credentials

## Data Flow

1. **Export**: Pull new Coros activities via Coros API or web scraping
2. **Convert**: Ensure activities are in FIT format (Coros may already export as FIT)
3. **Upload**: Automate Garmin Connect manual upload process
4. **Deduplication**: Track uploaded activities to avoid duplicates

## Key Components

### Coros Data Export

-   Use existing `coros-api` GitHub project as reference for bulk FIT export
-   May need to reverse engineer Coros authentication/API endpoints
-   Focus on activities from last 24-48 hours to catch any delayed syncs

### Garmin Connect Upload

-   Reverse engineer the manual upload web endpoint
-   Handle Garmin Connect authentication (likely session-based)
-   Mimic browser behavior for file uploads
-   Error handling for upload failures

### GitHub Actions Workflow

```yaml
name: Sync Coros to Garmin
on:
    schedule:
        - cron: "0 0 * * *" # Daily at midnight UTC
    workflow_dispatch: # Allow manual triggers

jobs:
    sync:
        runs-on: ubuntu-latest
        steps:
            - uses: actions/checkout@v4
            - uses: actions/setup-python@v4
              with:
                  python-version: "3.11"
            - name: Install dependencies
              run: pip install -r requirements.txt
            - name: Run sync
              env:
                  COROS_USERNAME: ${{ secrets.COROS_USERNAME }}
                  COROS_PASSWORD: ${{ secrets.COROS_PASSWORD }}
                  GARMIN_USERNAME: ${{ secrets.GARMIN_USERNAME }}
                  GARMIN_PASSWORD: ${{ secrets.GARMIN_PASSWORD }}
              run: python sync.py
```

## Required Secrets

-   `COROS_USERNAME`: Coros account email
-   `COROS_PASSWORD`: Coros account password
-   `GARMIN_USERNAME`: Garmin Connect email
-   `GARMIN_PASSWORD`: Garmin Connect password

## Dependencies

-   `requests`: HTTP client for API calls
-   `python-garminconnect`: Unofficial Garmin Connect library (if available for uploads)
-   `beautifulsoup4`: HTML parsing if web scraping needed
-   `python-fitparse`: FIT file manipulation if needed
-   `python-dateutil`: Date handling for activity filtering

## Implementation Notes

### Challenges to Solve

1. **Coros Authentication**: May need to reverse engineer login flow
2. **Garmin Upload Automation**: No official API, need to mimic web interface
3. **Duplicate Prevention**: Track what's already been uploaded
4. **Rate Limiting**: Respect both platforms' request limits
5. **Error Handling**: Network failures, authentication issues, etc.

### Data Storage

-   Use GitHub repository files to track upload state
-   Simple JSON file with uploaded activity IDs and timestamps
-   Commit back to repo after successful runs

### Testing Strategy

-   Start with manual testing of each component
-   Use GitHub Actions workflow_dispatch for manual testing
-   Implement dry-run mode for testing without actual uploads

## Success Criteria

-   Coros running activities appear in Garmin Connect within 24 hours
-   No duplicate activities created
-   Robust error handling and logging
-   Minimal maintenance required

## Future Enhancements

-   Web dashboard for monitoring sync status
-   Support for other activity types beyond running
-   Bidirectional sync capabilities
-   Integration with other fitness platforms`,
  `kind`: `other`,
  `summaryTitle`: `claude.md for Coros to Garmin Connect Sync Project`
    }
