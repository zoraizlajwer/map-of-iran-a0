# 🗺️ Map of Iran (A0)

A large-format reference map of Iran, built from scratch in ArcGIS Pro. It started as photos of printed atlas pages and ended as a finished A0 print. This was a team semester project for my BS in GIS at the University of the Punjab.

![Map of Iran](iran-map-a4.png)

---

## 📋 Map details

| | |
|---|---|
| **Format** | A0 print (A4 preview shown above) |
| **Scale** | 1:2,500,000 (1 cm = 25 km) |
| **Coordinate system** | WGS 1984 Web Mercator Auxiliary Sphere |
| **Software** | ArcGIS Pro |
| **Source** | Pages of the National Geographic Atlas, photographed by phone |
| **Relief** | ArcGIS Pro basemap |

## 🧭 What's on the map
- **Settlements:** capital city and major cities, labelled
- **Transportation:** road network
- **Natural features:** dry areas, water bodies, sea and gulf
- **Administrative:** international boundary of Iran, neighbouring countries and the disputed coastal area

## 🛠️ How it was made

1. **Capturing the source.** The atlas pages were our only data, so we photographed them with phones.
2. **Georeferencing and stitching.** Georeferenced each image and stitched them into one continuous base.
3. **Digitizing.** Digitized the boundary of Iran and neighbouring countries, roads, cities, water bodies and other features, and entered attributes (like city and country names) while digitizing.
4. **Symbology.** Built custom symbology for each layer to get the look I wanted.
5. **Labelling.** Converted labels to annotation and then placed and aligned them by hand so they read cleanly.
6. **Layout.** Started designing the A0 layout as soon as the data was ready, so I could see the design come together early.
7. **Print test.** Printed it, checked it at full size, fixed inconsistencies, then reprinted and submitted the final version.

## 💡 Challenges
- **Georeferencing drift:** after georeferencing, the map was misaligned and ended up in the ocean, so we had to fix the control points, and projection.
- **Topology errors:** cleaning up digitized boundaries and shared edges took careful checking.
- **Labelling:** dense areas needed a lot of manual annotation work to avoid overlaps.
- **Designing at A0:** it was my first large-format map, and things that look fine on screen can look very different at print size.

## 🎯 What I'm proud of
The typography, the colour palette, and getting a clean, readable result at A0 on my first large-format project.

## 👥 Team
Designed and led by **Zoraiz Lajwer** but the overall map design, boundary and feature digitizing, and final visualization is done with the help of:
- [Maheen Sajjad](https://github.com/maheengis1-tech)
- Talha Imam
- Syed Bilal Gillani

<!--
## 📁 Files
- `images/iran-map-a4.png`: preview of the final map

*More files (full-resolution export, process screenshots) coming soon.*
-->

## 📌 Note on data
The map was digitized from printed atlas pages for an academic project. It is not an official or authoritative map.

---
[LinkedIn post](https://lnkd.in/p/dsJCzVRY) · [Portfolio](https://zoraizlajwer.github.io)
