Welcome to the photomanage wiki!

# Purpose
This project is for managing media files on disk and placing these files into a basic directory structure for perusal and retrieval. This is an ongoing project and the parameters change over time. In this project, I make extensive use of the excellent [Exiftool](https://exiftool.org/) for looking at EXIF data in the files. I also use the very helpful [csvkit](https://github.com/wireservice/csvkit) to manage csv files.

# Source
Over time (20+ years), I've stored media files in many different ways. I've whittled the sources of how these files are stored into three. Both Google and Flickr now exist on disk. The current task is to copy files from Apple Photos libraries package directory structure into a more flat structure. The final task will be to combine all these sources into one directory structure. The process will include creating unique files (no images lost) and then to remove duplicates. Removing duplicates will be the final step. I'd rather err on the side of creating dupes rather than loosing images.

## Google Photos
Photos have been downloaded from Google via Takeout. The zip files are expanded and live on an external drive. These photos are group by GP Albums (some of which correspond to old Aperture libraries) 

## Flickr
Zip files from downloads have been expanded and stored on external drive by year

## Apple Photo Libraries
April 12, 2020: Update - I used the Apple Photos app to export the photos. I made Smart Albums based on year for each of the Photos Libraries. Then I just Exported the contents of the Smart Albums to a directory on disk.
April 11, 2020: This is a current task. The idea is to take the images in several libraries (Masters) and move them into folders according to Year/Month. Below are notes that inform the process:

* To choose the library to open in Photos, press the Option key while starting Photos

* Photos that have the same relative filename can be different photos! So can't rely on that filename, obviously. I need to have a scheme that names each file uniquely as if all photos would be in the same directory.

* Filename extensions to keep:
  * JPG, jpg, MOV, mov, NEF, PNG, png, m4v, MP4, mp4, JPEG, jpeg 

* Which Date shows the actual date the photo was taken? Determine which files have Date Created. For the files that do not have Date Created, use another date.

Determine which jpeg files do not have Date Created and display the File Modification date (provide by file system - not EXIF)

`exiftool -r -filename -filemodifydate -if '(not $createdate) and $filetype eq "JPEG"' ./Masters`

Determine the filetypes for files that are not 'jpeg'

`exiftool -r -filetype -filemodifydate -if ' $filetype ne  "JPEG"' ./Masters`

Create a csv file

`exiftool -csv -r -filetype -filemodifydate -if ' $filetype ne "JPEG"' ./Masters > out.csv`

Using the command line to copy a file and preserving Create Date, Date/Time Original
` cp -p file1 file2`






