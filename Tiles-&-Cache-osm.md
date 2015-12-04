# Zoomable image with Leaflet
http://build-failed.blogspot.fr/2012/11/zoomable-image-with-leaflet.html

## GDAL
GDAL is a translator library for raster and vector geospatial data formats that is released under an X/MIT style Open Source license by the Open Source Geospatial Foundation. 

### Install
#### Bin
* Debian like : ```apt-get install gdal-bin python-gdal``` _python3-gdal_  <--- optionnal ?
* Others : http://trac.osgeo.org/gdal/wiki/DownloadingGdalBinaries

## gdal2tiles
generates directory with TMS tiles, KMLs and simple web viewers
* [manpage](http://www.gdal.org/gdal2tiles.html)
* [project home](http://www.klokan.cz/projects/gdal2tiles/)

##gdal2tiles-leaflet
Generate raster image tiles for use with leaflet.
* This is a modified version of gdal2tiles.py which adds support for raster images as plain 2D maps in leafletjs.

[project home](https://github.com/commenthol/gdal2tiles-leaflet)

# StepbyStep integration

Resume based on pedro's build-failed blog post
* gdal_translate -of JPEG -outsize 16384 16384 source.jpg dest.jpg
* gdal2tiles.py -p raster -z 0-6 -w none dest.jpg
* dest folder move to www folder
* multimap tested over [tombatossals Tiles example](http://tombatossals.github.io/angular-leaflet-directive/#!/examples/tiles)