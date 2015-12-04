# Zoomable image with Leaflet
http://build-failed.blogspot.fr/2012/11/zoomable-image-with-leaflet.html

## GDAL
GDAL is a translator library for raster and vector geospatial data formats that is released under an X/MIT style Open Source license by the Open Source Geospatial Foundation. 

### Install
#### Bin
* Debian like : apt-get install gdal-bin python3-gdal
* Others : http://trac.osgeo.org/gdal/wiki/DownloadingGdalBinaries

## gdal2tiles
generates directory with TMS tiles, KMLs and simple web viewers
* [manpage](http://www.gdal.org/gdal2tiles.html)
* [project home](http://www.klokan.cz/projects/gdal2tiles/)

##gdal2tiles-leaflet
Generate raster image tiles for use with leaflet.
* This is a modified version of gdal2tiles.py which adds support for raster images as plain 2D maps in leafletjs.

[project home](https://github.com/commenthol/gdal2tiles-leaflet)

