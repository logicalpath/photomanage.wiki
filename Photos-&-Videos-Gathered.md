## What I have

[Photomanage](https://github.com/logicalpath/photomanage) is a repo for managing personal photos. Currently, this is for managing a static set of photos and videos. There are about 33,000 files totaling 141 Gigabytes. The database maps exif data to all the files. A table of thumbprints exists for about 31,800 files (only 15 images failed to produce thumbprints). There are about 1,100 video files. 

The full image files and video files live in an external drive.

	31,800 Images + 1,100 Videos = 33,000 Total.

The media dates back to ~ 1998. The next step is to identify the media that I want to keep. There are duplicates images, out of focus images, poor quality images and images I just don’t care to keep.

## Curating the Media

A note about the notion of ‘keeping’ files. My idea is that I would build a table of media filenames that I want to remove. Then, I would create a copy of the files on disk. For example, if all the files are in subdirectories  of a directory called ‘uuid’, then I would

 `cp -Rp uuid wip-uuid`
 
 and remove files from 
 
 `wip-uuid`
 
 This way, I don’t loose files due to processing mistakes. I’ll refer to copied files as the ‘WIP collection’

A programmatic way to identify duplicates is to create a table that shows all the files that have the exact same create date. Of the duplicates, I noticed that some are copies of NEF (raw) files. The quality of the raw files are much better, so I’d opt to keep those copies. 

Other ways to identify duplicates include AI or the old fashioned ‘just look at the photo’. Using AI would involve an api. Perhaps I could ask for which photos in a set appear similar. I’m hesitant to have a model identify people - I’m not trusting of providing that information to the machine.

As for culling videos, all I got at the moment is ‘just watch the video’. I’m sure there are AI programmatic ways to help, I just haven’t looked into them. 

### Using Datasette

I use [Datasette](https://datasette.io) to help me explore the metadata. I can also look at thumbprints and identify files that I want to remove. I could accomplish this by ~adding a checkbox in a UI/Page display of images~, then create a separate table listing the files to remove. Note: After an office hour session with Simon Willison, he added a [checkbox capability](https://simonwillison.net/2024/Aug/16/datasette-checkbox/)!

The mechanism to actually remove the file from the WIP collection is TBD. The notion I have is that a table or tables will contain the filenames of the file to remove (or not include). The difference is to physically remove the file or not copy it to the next collection in the processing step, which I will call the ‘curated collection’. Currently, the WIP collection has subdirectories named 0 - F, under a directory name ‘uuid’. Inside each directory are files with names that start with that character. The filenames are UUID’s that were generated when files were renamed in their original directories. The files were then moved to subdirectories under ‘uuid’:

```
√ MediaFiles > tree -d uuid
uuid
├── 0
├── 1
├── 2
├── 3
├── 4
├── 5
├── 6
├── 7
├── 8
├── 9
├── a
├── b
├── c
├── d
├── e
└── f
```

In the WIP collection, the files are evenly distributed in the subdirectories. Files marked for removal (maybe exclusion is a better term) they will not be copied to the next collection. So the curated collection will not have an even distribution of files in the subdirectories. Does this matter? (perhaps not with new indexes). I don’t want to rename files - then I’d have to change all the references in the database.


## Engaging with the Curation

The notion here is to view the media by date, location, and other shapes as they become available. The basics here are date and location when available. There are photos that do not have dates, and same may be true of videos. Media can have several dates that indication when the file was created. Some work needs to be done to decide what I’ll call the hierarchy of available dates, then choose the most appropriate date. For example, if there is no `CreateDate`, then use `DateCreated` and so forth. Other shapes, could include Events, or people (If I decide to identify people). Events could refer to media that records an event, or it could refer to external events. Think:

>   Show pictures that were taken during the Summer Solstice for the last 2 years.

Or, combine time and location:

>   In the last 5 years, when was I in Los Angeles?

 
  
	 

