# Alberta-Moose-Home-Range-Automation
This project demonstrates an automated ArcGIS Pro workflow for wildlife home range analysis using GPS collar observations from Alberta Moose. The script automates the creation of Minimum Convex Polygon (MCP) home ranges, area calculations, Kernel Density Estimation (KDE), and summary outputs for multiple individuals.

This repository was developed as part of a wildlife GIS automation portfolio project.

# Objectives
  - Automate MCP Home Range Generation
  - Calculate Home Range Area (km2)
  - Automate Kernel Density Estimation (KDE)
  - Generate Summary Tables
  - Reduce Manual Geoprocessing Steps Through Python Scripting

# Workflow
Input Data
  - ABoVE Alberta Moose GPS Point Observations
Automated Processes
  - Separate GPS Observations By Individual Animal
  - Generate Minimum Convex Polygon (MCP) Home Ranges
  - Calculate MCP Area In Square Kilometers
  - Create Kernel Density Estimation (KDE)
  - Export Output Layers
  - Generate Summary Table
Outputs
  - MCP Polygons
  - KDE Rasters
  - Area Summary Table
  - Final Cartographic Map

# Resulting Map
<img width="2550" height="3300" alt="Alberta Moose KDE Map" src="https://github.com/user-attachments/assets/65b54fb6-b7f8-4178-a2bd-5e0572667cbc" />

# Technologies Used
  - ArcGIS Pro
  - ArcPy (Spatial Analyst Extension)
  - Python

# Script Highlights
  - Feature Layer Creation
  - Iterative Processing With Loops
  - Field Calculations
  - Raster Analysis
  - Automated Output Generation
  - CSV Export

# Skill Demonstrated
  - Wildlife GIS
  - Movement Ecology Analysis
  - Home Range Estimation
  - Geoprocessing Automation
  - Python Scripting
  - ArcPy Development
  - Cartography

# Data Source
GPS collar data used in this project was obtained from

ABoVE: Boutin Alberta Moose
University of Alberta
Bohm H, Neilson E, de la Mare C, Boutin S (2014) Wildlife habitat effectiveness and connectivity: moose ecology project summary report 2010-2012: Final report. 41 p.

# Author
Adrie Hippard

M.S. Geography & Environmental Sustainability (Geospatial Technologies) 

University of Oklahoma

This dataset was used for educational and portfolio-development purposes only.
