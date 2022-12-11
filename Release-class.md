```php
/*
    CLASS: Release
    
    CLASS MEMBERS:

    (Party) sender: who sends the message
    (Party) sentOnBehalfOf: sent on behalf of (if necessary)
    (Party) recipient: recipient
    (string) DPID: your DDEX DPID
    (string) MessageSender: who sends the message (your company name)
    (string) releaseId: the id of the release (must be unique)
    (string) releaseThreadId: the thread id of the release (must be unique)
    (boolean) isBackfill: release is backfill
    (string) updateIndicator: is message original or update (OriginalMessage/UpdateMessage)
    (string) messageControl: message control type (for compability) (LiveMessage/TestMessage)
    (string) releaseTitle: the main title of the release 
    (string) releaseSubtitle: sub title
    (string) releaseCoverArt: path to the image; will be the cover art of the release. Must be the format supported by your store/delivery platform! (ex. JPG, 3000x3000)
    (array Track) releaseTracks: an array of Track classes.
    (string) releaseRecordLabel: the record label
    (string) releaseDate: the release date in DDEX supported format
    (string) releaseEAN: ICPN EAN of the release
    (string) releaseCatalogNo: the catalog number of the release
    (integer) releaseGenre: the ID of the genre supported by this library (please use the memo)
    (array Artist) releaseArtists: an array of artists and their roles
    (string no/yes/clean/noinfo/unk) releaseExplicit: is release explicit or not
    (integer) releasePLineYear: p line year
    (string) releasePLine: p line (must start with a year!)
    (integer) releaseCLineYear: c line year
    (string) releaseCLine: c line (must start with a year!)
    (Deal) releaseDeal: the class that contain deal info
*/

class Release
{
    public $sender;
    public $sentOnBehalfOf;
    public $recipient;
    public $releaseId = "";
    public $releaseThreadId = "";
    public $isBackfill = false;
    public $updateIndicator = 'OriginalMessage';
    public $messageControl = 'LiveMessage';
    public $releaseTitle = "";
    public $releaseSubtitle = "";
    public $releaseCoverArt = null;
    public $releaseTracks = [];
    public $releaseRecordLabel = ""; # Not necessary
    public $releaseDate = ""; # Not necessary
    public $releaseICPN = "";
    public $releaseICPNIsEan = true;
    public $releaseCatalogNo = ""; # Not necessary
    public $releaseProprietaryId = '';  # Not necessary
    public $releaseGenre = '';
    public $releaseArtists = [];
    public $releaseExplicit = 'unk';
    public $releasePLineYear = 2022; # Not necessary (if releasePLineYear or releasePLine is empty, this property will not be displayed)
    public $releasePLine = ""; # Not necessary (if releasePLineYear or releasePLine is empty, this property will not be displayed)
    public $releaseCLineYear = 2022; # Not necessary (if releaseCLineYear or releaseCLine is empty, this property will not be displayed)
    public $releaseCLine = ""; # Not necessary (if releaseCLineYear or releaseCLine is empty, this property will not be displayed)
    public $releaseDeal = [];
    public $releaseType = 'Album';
    public $releaseDisplayArtist = '';
    public $releaseNoData = false;
```
In Release class, you must specify the information about your release. In "sender", "recipient", "sentOnBehalfOf" properties you must to specify party participants with Party class. In "releaseId" and "releaseThreadId" you must specify unique ID for release bulk upload. If your release is backfill, please set "isBackfill" property is True. If your release is new, specify set updateIndicator property to "OriginalMessage", or "UpdateMessage" if otherwise. In messageControl property you must to set "LiveMessage" if your release intended for commercial upload, or "TestMessage" if your release indended for testing purposes. In "releaseTitle" and "releaseSubtitle" properties you must specify the title and subtitle of your release. In "releaseCoverArt" you must to specify artwork of release (see Artwork class). For release identification, in releaseICPN property you must to specify the release barcode