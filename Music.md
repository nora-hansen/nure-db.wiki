# Music
The Music table (will) hold all my music tracks. These include, but are not limited to:
* Original compositions
> * Finished works
> * WIPs (Abandoned and still in progress)
> * Instrumentals
> * Works with vocals (with lyrics or gibberish)
> * Publicly available or private
> * Alternate versions
* Remixes of works that are not mine
* Shitposts

### Relationships to other tables
- Source
> - Where the work can be found
> - May be found online, or locally
> - If the work is missing, will be null
- Vocalist
> - What vocalist(s) are present in the work
- Music
> - If it is a remake/mix/master, this relationship is with the original
- Artwork
> - Artworks created specifically for the work
- Profile
> - What profile the work is posted under
- Release
> - Album/EP/Single it is included in

### Table structure

| id      | title  | seconds | firstDate | latestDate | daw    | description | lyrics | isrc   | isRemake |
|---------|--------|---------|-----------|------------|--------|-------------|--------|--------|----------|
| integer | string | integer | date      | date       | string | string      | string | string | boolean  |

*id* - Unique identifier

*title* - Title of work

*seconds* - Length in seconds

*firstDate* - Date the project was originally created

*latestDate* - Date of last export

*daw* - What DAW (Digital Audio Workstation) was used

*description* - Details (What, why, how...)

*lyrics* - Uh, self explanatory

*isrc* - Uh

*isRemake* - :)
