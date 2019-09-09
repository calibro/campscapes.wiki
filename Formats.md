# Formats

Here you can find the formats of the file we need.

| file type           | format                                                       | notes                                                                                      |
| ------------------- | ------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| image               | .jpeg or .png                                                | try to limit the file size ~5MB                                                            |
| document            | .pdf or [.md](https://www.markdownguide.org/getting-started) | try to limit the pdf size. use [small pdf](https://smallpdf.com/compress-pdf)              |
| video               | .mp4                                                         | try to limit file size. Video codec must be H.264                                          |
| audio               | .mp3                                                         | -                                                                                          |
| building footprints | .geojson                                                     | CRS must be: WGS84 datum (EPSG:4326), with longitude and latitude units of decimal degrees |
| aerial view         | .geoTIFF                                                     | CRS must be: WGS84 datum (EPSG:4326), with longitude and latitude units of decimal degrees |

### File naming convention

- Avoid character spaces in filenames. Although this is perfectly acceptable for local files on a Macintosh or Windows machine, character spaces are not recognized by other systems. It is common to use an underscore or hyphen character to visually separate words within filenames. Hyphens are sometimes preferred because they tend to better enable search engines to index the individual words in a filename.
- Avoid special characters such as accents, ?, %, #, /, and : in filenames. It is best to limit filenames to letters, numbers, underscores (in place of character spaces), and hyphens.
- Use proper suffixes. eg: image files suffix should be named .jpg or .jpeg or .png (lowercase). If your files do not have the correct suffix, the server might not send the proper HTTP Content-Type header, and thus the browser may not recognize the files as web-based files.
- Consistently using all lowercase letters in filenames, while certainly not necessary, may make them easier to remember. In addition, filenames are case-sensitive on some servers, so keeping them all lowercase avoids potential hassles.
- Keep filenames as short as possible. They add to the size of the file (and they can be a nuisance to remember).
