# Changelog — ECOWAS Dashboard

All notable changes to the ECOWAS Dashboard will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/), and this project adheres to [Semantic Versioning](https://semver.org/).

## [2.0.1] — 2026-05-24

### Changed
- Production release with live data integration
- Updated API endpoints for production data sources
- Enhanced regional snapshot with real-time aggregates
- Improved country comparison tool performance
- Optimized SVG map rendering for faster load times
- Better mobile layout with touch-friendly controls

## [1.0.0] — 2026-05-23

### Added
- Initial release of the ECOWAS Economic Dashboard
- Regional economic overview for 15 West African member states
- Interactive SVG map visualization of member states
- Key economic indicators dashboard (GDP, inflation, trade balance, population)
- Country comparison tools
- Top exporters ranking
- Regional aggregates and averages
- Time-series trend charts
- Mobile-responsive design
- Dark theme optimized for data exploration

### Technical
- Single-file HTML application
- Vanilla JavaScript with async API calls
- Data from `political_economy.economic_indicators` + `public.*_worldbank` tables
- API: `/api/data/economic/*` endpoints
- Map rendered with SVG (no external mapping library dependency)
