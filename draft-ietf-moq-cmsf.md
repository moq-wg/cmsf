---
title: "CMSF- a CMAF compliant implementation of MOQT Streaming Format"
category: info

docname: draft-ietf-moq-cmsf-latest
submissiontype: IETF
number:
date:
consensus: true
v: 3
area: "Web and Internet Transport"
workgroup: "Media Over QUIC"
keyword:
 - moq
 - moqt
 - MSF
 - CMAF
venue:
  group: "Media Over QUIC"
  type: "Working Group"
  mail: "moq@ietf.org"
  arch: "https://mailarchive.ietf.org/arch/browse/moq/"
  github: "moq-wg/cmsf"
  latest: "https://moq-wg.github.io/cmsf/draft-ietf-moq-cmsf.html"

author:
  -
    ins: W. Law
    name: "Will Law"
    organization: Akamai
    email: wilaw@akamai.com

normative:
  MoQTransport: I-D.draft-ietf-moq-transport-23
  MSF:  I-D.draft-ietf-moq-msf-02
  LOC: I-D.draft-ietf-moq-loc-05
  CMAF:
    author:
      - name: International Organization for Standardization
        org: ISO
    title: "Information technology — Multimedia application format (MPEG-A) — Part 19:
            Common media application format (CMAF) for segmented media"
    date: 2021-10
  BASE64: RFC4648
  CENC:
    author:
      - name: International Organization for Standardization
        org: ISO
    title: "Information technology — MPEG systems technologies — Part 7:
            Common encryption in ISO base media file format files"
    date: 2024-08
    seriesinfo:
      ISO/IEC: 23001-7:2024

informative:
  DASH:
    author:
      - name: International Organization for Standardization
        org: ISO
    title: "Information technology — Dynamic adaptive streaming over HTTP (DASH) —
            Part 1: Media presentation description and segment formats"
    date: 2022-08
    edition: 5
    seriesinfo:
      ISO/IEC: 23009-1:2022
  DASHIF-ECCP:
    author:
      - name: DASH Industry Forum
        org: DASH-IF
    title: "DASH-IF Interoperability Points; Part 6: Content Protection"
    target: https://dashif.org/docs/IOP-Guidelines/DASH-IF-IOP-Part6-v5.0.0.pdf
    date: 2022-01
  EME:
    author:
      - name: W3C
        org: W3C
    title: "Encrypted Media Extensions"
    target: https://www.w3.org/TR/encrypted-media/
    date: false
  EME-CENC:
    author:
      - name: W3C
        org: W3C
    title: '"cenc" Initialization Data Format'
    target: https://www.w3.org/TR/eme-initdata-cenc/
    date: false

...

--- abstract

This document updates MOQT Streaming Format by defining optional syntax and semantics
for carrying CMAF-packaged media.


--- middle

# Introduction

CMAF compliant MOQT Streaming Format (CMSF) is a media format designed to deliver CMAF [CMAF]
and LOC [LOC] compliant media content over MOQ Transport (MOQT) [MoQTransport]. CMSF extends
MSF and retains all the scope, capabilities and features of MSF including the catalog
format, timeline, ABR switching and LOC support. CMSF is targeted at real-time and
interactive levels of live latency, as well as VOD content.

This document describes version 1 of the CMSF streaming format.

# MSF Extension
All of the specifications, requirements, and terminology defined in [MSF] apply to
implementations of this extension unless explicitly noted otherwise in this document.

# CMAF Packaging

## Initialization headers {#initheaders}
A CMAF header is a sequence of CMAF constrained ISO BMFF boxes that do not reference any
media samples, but are associated with a CMAF track and are necessary for initializing
the decoding of the subsequent CMAF fragments.

The header for a given MOQT Track MUST be added to the catalog by generating an initDataList
entry with a "type" of "inline", a "data" value of the header encoded using [BASE64] and an
"id" which is unique across the initDataList items. That "id" value is then inserted as the
value of an "initRef" property in all tracks which use that header for initialization.

## Switching sets and tracks
This specification defines a direct mapping between CMAF Tracks ([CMAF] Section 3.2.1) and
MOQT tracks ([MoQTransport] Section 2.4).

CMAF switching sets are a set of one or more CMAF tracks ([CMAF] Section 3.2.1), where each
track is an alternative encoding of the same source content and are constrained to enable
seamless track switching ([CMAF] Section 3.3.9).

Each CMAF track in a switching set MUST be transmitted as a separate MOQT Track. The
catalog entry for each of these tracks in the switching set MUST carry an Alternate group
(altGroup) key with a common value.

The MOQT Group numbers within these switching set tracks MUST be media time-aligned.
Mandating the track being media time-aligned requires that the presentation time of the
first media sample contained within the first MOQT Object of each MOQT Group is identical.

## Object Packaging

The payload of each Object is subject to the following requirements:

* MUST contain at least one Movie Fragment Box (moof) followed by a Media Data
  Box (mdat). This is equivalent to requiring that each Object hold at least one CMAF
  Chunk. The Movie Fragment Box (moof) MUST contain a Movie Fragment Header Box
  (mfhd) and a Track Fragment Box (traf) whose Track Fragment Header Box (tfhd) has
  a track_ID matching that of a Track Box (trak) in the CMAF header.
* MAY contain multiple successive CMAF Chunks.
* MUST contain a single track.

## Group Packaging

Each MOQT Group

* MUST begin with an Object containing a stream access point (SAP) type 1 or 2.
* MUST contain one or more contiguous independently coded sequences of media samples.
* The Group boundary MUST align with a CMAF Fragment boundary. CMAF Fragments and CMAF
  Chunks MUST NOT span Groups.

## Catalog description

### CMAF packaging type
This specification extends the allowed packaging values defined in [MSF]
to include one new entry, as defined in Table 1 below:

| Name              |   Value         |      Reference        |
|:==================|:================|:======================|
| CMAF              | cmaf            | This RFC              |

Every Track entry in a CMSF catalog carrying CMAF-packaged media data MUST declare a
"packaging" type value of "cmaf".

### Max SAP starting types
This specification adds two track-level catalog fields, as defined in Table 2 below:

| Field                       |  Name                  |           Definition      |
|:============================|:=======================|:==========================|
| Max Group SAP starting type | maxGrpSapStartingType  | {{maxgrpsapstartingtype}} |
| Max Object SAP starting type| maxObjSapStartingType  | {{maxobjsapstartingtype}} |

#### Max Group SAP starting type {#maxgrpsapstartingtype}
Location: T    Required: Optional   JSON Type: Number

A number indicating the maximum SAP type the MOQT Groups in the track start with.

#### Max Object SAP starting type {#maxobjsapstartingtype}
Location: T    Required: Optional   JSON Type: Number

A number indicating the maximum SAP type the MOQT Objects in the track start with.

### Inband event messages {#emsg}
CMAF fragments may carry Event Message boxes (emsg) [CMAF], which convey timed metadata
such as ad insertion cues or ID3 tags in-band with the media. This specification adds one
track-level catalog field, as defined in Table 3 below, that tells a subscriber about event
messages a track may carry:

| Field                  |  Name       |           Definition      |
|:=======================|:============|:==========================|
| Inband event messages  | emsg        | {{emsgfield}}             |

#### Inband event messages {#emsgfield}
Location: T    Required: Optional   JSON Type: Array

An array of JSON Objects, each of which identifies one type of event message that MAY
be present in the track. Each Object contains the following fields:

schemeIdUri:
: A String that identifies the scheme of the event message. It is matched against the
  scheme_id_uri field of the Event Message box. This field is required.

value:
: A String that identifies a value within the scheme. It is matched against the value
  field of the Event Message box. This field is optional. If it is absent, the entry
  matches Event Message boxes with that schemeIdUri and any value. A value of "" matches
  only Event Message boxes whose value field is empty.

The following rules apply:

* The emsg field MUST NOT be present on a track whose packaging value is not "cmaf".
* If present, the array MUST contain at least one entry. Two entries MUST NOT have the
  same schemeIdUri and value. An entry without a value already covers every value of its
  scheme, so it MUST NOT be combined with another entry that has the same schemeIdUri.
* The emsg field is a hint to the subscriber and is not an exhaustive list. A track MAY
  carry Event Message boxes that do not match any entry in its emsg field, and a track
  without an emsg field MAY carry Event Message boxes. A subscriber MUST NOT conclude
  from the catalog that a track carries no Event Message boxes of a given scheme.
* The presence of an entry does not require that the track carry any matching Event
  Message boxes.
* Event Message boxes are carried within the Object payload, in the positions allowed
  by [CMAF], and are part of the CMAF chunk that they precede.
* Tracks that share an altGroup value MAY declare different emsg entries and carry
  different events. A subscriber that needs the events declared on a particular track
  can use the catalog to decide which track to subscribe to.
* A subscriber MAY ignore Event Message boxes whose scheme it does not support.

Event Message boxes are visible only to subscribers of the track that carries them. A
publisher that needs to deliver timed metadata independently of a media track can use an
Event Timeline track as defined in [MSF].

## Event Timelines

### SAP Type timeline {#saptypetimeline}
CMSF defines a special instance of an Event Timeline track, termed the SAP Type timeline
track. Its purpose is to convey information about the distribution of Stream Access Point
types and their associated Earliest Presentation Times.

In the catalog, the SAP-type timeline track MUST include a 'packaging' value of 'eventtimeline'
and MUST include an 'eventType' value of 'org.ietf.moq.cmsf.sap'.

In the SAP Type timeline JSON payload:

* The index reference MUST be 'L' for Location
* The data field is a JSON Array containing two integers. The first integer defines SAP type
  with an allowed value of 0,1,2 or 3. The value 0 indicates that the Object does not start
  with an ISOBMFF stream access point. The value equal to 1, 2, or 3 indicates that the Object
  begins with a stream access point of SAP type 1, 2, or 3, respectively. When the Object is
  the first Object in the Group, the value MUST be equal to 1 or 2. The second integer defines
  the earliest media presentation timestamp, rounded to the nearest millisecond, of all media
  samples in the Object defined by the Location of that record.

### SAP-type timeline track example
This shows an example of 30-fps HEVC-encoded content, in which each 4s Group begins with
SAP-type 2 (i.e., the first picture in the Group is an IDR picture, while there may be one or more
pictures in the Group following the IDR picture in decoding order but preceding it in output
order). After 2 seconds in each Group, there is a SAP-type 3, i.e., a CRA picture, which
is associated with one or more Random Access Skipped
Leading (RASL) pictures. A small buffer of frames (10 frames at 30 fps) is skipped/discarded
(RASL pictures) when the streaming session starts from the SAP-type 3 location. In this example,
the EPT is the presentation time of the first picture after the RASL pictures in decoding order;
all pictures after the RASL pictures can be fully correctly decoded and are thus presentable
when the streaming session starts from the SAP-type 3 location. Note that if the streaming session
starts from the start of the Group, then these RASL pictures can be fully correctly decoded and are
thus presentable.

~~~json
[
    {
        "L": [0,0],
        "data": [2,0]
    },
    {
        "L": [0,60],
        "data": [3,2100]
    },
    {
        "L": [1,0],
        "data": [2,4000]
    },
    {
        "L": [1,60],
        "data": [3,6100]
    }
]
~~~

# URL usage

CMSF inherits MSF semantics for the construction of URLs. In
particular, the fragment type of "msf" MUST be used when referencing CMSF
catalogs. An example CMSF URL is shown below:

moqt://example.com/server/config?a=1#msf:customer-123--catalog&b=2

# Content Protection {#contentprotection}

CMSF supports content protection using Common Encryption [CENC] for
CMAF-packaged media. This enables interoperability with existing DRM ecosystems
by reusing the signaling model established by DASH [DASH] and the DASH-IF
content protection guidelines [DASHIF-ECCP].

Content protection in CMSF differs from the encryption scheme defined in
[MSF] Section 4.4. While MSF defines an end-to-end encryption mechanism
using MoQ Secure Objects for LOC-packaged content, CMSF uses ISO Common
Encryption [CENC] applied at the CMAF media layer. In CMSF, the media
samples within CMAF chunks are encrypted as specified by [CENC], and the
DRM signaling is carried in the catalog rather than in per-object headers.

A key advantage of CENC-based content protection is that decryption can be
delegated to a Content Decryption Module (CDM) operating at a deeper system
level, potentially in hardware or a trusted execution environment. This
enables robust content protection through commercial DRM systems such as
Widevine, PlayReady, and FairPlay Streaming, where the decryption keys and
decrypted media are handled within a secure pipeline that is not accessible
to the application layer. This hardware-level protection is a requirement
for high-value content distribution and is not achievable with
application-layer encryption schemes alone.

## Content Protection catalog fields

Content protection information is signaled in the catalog at two levels:
a root-level `contentProtections` array containing DRM system descriptions,
and track-level references to those descriptions.

### Content Protections {#contentprotections}
Location: R    Required: Optional   JSON Type: Array

A JSON array of Content Protection objects at the root level of the catalog.
Each object describes a single DRM system configuration. Content protection
information MUST NOT be duplicated at the track level; all tracks reference
the root-level entries.

Each Content Protection object contains the following fields:

#### Reference ID {#refid}
Location: CP    Required: Required   JSON Type: String

A unique identifier for this content protection entry. Track entries
reference this value via the `contentProtectionRefIDs` field.

#### Default KIDs {#defaultkid}
Location: CP    Required: Required   JSON Type: Array of Strings

An array of default Key IDs (KIDs) expressed as UUID strings in the format
"xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx". These correspond to the
default_KID values defined in [CENC] Section 5. When multiple KIDs are
present, each identifies a key used to encrypt a different set of samples
(e.g., separate keys for different track types).

#### Scheme {#scheme}
Location: CP    Required: Required   JSON Type: String

The Common Encryption protection scheme as defined in [CENC]. Allowed
values are:

| Name  | Value | Description                                         |
|:======|:======|:====================================================|
| CENC  | cenc  | AES-CTR full sample and sub-sample encryption       |
| CBCS  | cbcs  | AES-CBC pattern-based encryption with subsample     |

The RECOMMENDED scheme for CMSF is "cbcs", since FairPlay Streaming
supports only "cbcs". The two schemes are mutually exclusive: content
encrypted with one of them cannot be decrypted by a DRM system that
supports only the other ([DASHIF-ECCP] Section 6). To also reach DRM
systems that support only "cenc", a publisher can offer each encrypted
track in both schemes, as DASH-IF requires when both schemes are used.
Tracks that carry the same content in different schemes SHOULD use
different content keys. All tracks of a switching set MUST use the same
scheme.

#### DRM System {#drmsystem}
Location: CP    Required: Required   JSON Type: Object

An object describing the DRM system associated with this content protection
entry. It contains the following fields:

##### System ID {#systemid}
Location: DS    Required: Required   JSON Type: String

The DRM System ID expressed as a UUID string. Well-known system IDs include:

| DRM System   | System ID                            |
|:=============|:=====================================|
| Widevine     | edef8ba9-79d6-4ace-a3c8-27dcd51d21ed |
| PlayReady    | 9a04f079-9840-4286-ab92-e65be0885f95 |
| FairPlay     | 94ce86fb-07ff-4f43-adb8-93d2fa968ca2 |
| ClearKey     | e2719d58-a985-b3c9-781a-b030af78d30e |

The ClearKey system ID is the one DASH-IF assigns to W3C Clear Key [EME]
([DASHIF-ECCP] Section 8). It differs from the Common SystemID
"1077efec-c0b2-4d02-ace3-3c1e52e2fb4b" ([EME-CENC] Section 4), which
identifies a PSSH box format that any DRM system can use, not a DRM
system; see {{clearkey}}.

##### License URL {#laurl}
Location: DS    Required: Optional   JSON Type: Object

An object containing the URL of the license acquisition service. The object
has the following fields:

* `url` (String, Required): The URL of the license server.
* `type` (String, Optional): The license protocol type (e.g., "EME-1.0").

##### Certificate URL {#certurl}
Location: DS    Required: Optional   JSON Type: Object

An object containing the URL of the DRM certificate service. This field is
REQUIRED for DRM systems that require a server certificate (e.g., FairPlay
Streaming). The object has the following fields:

* `url` (String, Required): The URL of the certificate server.
* `type` (String, Optional): The MIME type of the certificate resource
  (e.g., "application/pkcs7-mime", "application/x-x509-ca-cert"). This
  corresponds to the certType attribute defined in [DASHIF-ECCP].

##### Authorization URL {#authzurl}
Location: DS    Required: Optional   JSON Type: Object

An object containing the URL of an authorization service. The object
has the following fields:

* `url` (String, Required): The URL of the authorization server.
* `type` (String, Optional): The authorization protocol type.

##### PSSH {#pssh}
Location: DS    Required: Optional   JSON Type: String

A Base64-encoded [BASE64] Protection System Specific Header (PSSH) box
as defined in [CENC] Section 8.1. The PSSH box contains DRM
system-specific initialization data needed by the client to acquire
a license. This field SHOULD be present for DRM systems that require
PSSH data (e.g., Widevine, PlayReady).

##### Robustness {#robustness}
Location: DS    Required: Optional   JSON Type: String

A string indicating the minimum robustness level required by the DRM system.
The interpretation of this value is DRM system-specific.

### Content Protection Reference IDs {#contentprotectionrefids}
Location: T    Required: Optional   JSON Type: Array of Strings

An array of Reference ID strings (see {{refid}}) identifying which content
protection entries from the root-level `contentProtections` array apply to
this track. When this field is present, the track content is encrypted
using Common Encryption [CENC] and the subscriber MUST acquire appropriate
licenses before decryption.

When this field is absent, the track content is not protected by Common
Encryption.

## Initialization data for protected tracks

For protected CMAF tracks, the initialization data (carried in the catalog
`initDataList` array, as defined in {{initheaders}}) MUST include the Protection
Scheme Information Box ('sinf') containing the Scheme Type Box ('schm')
and Scheme Information Box ('schi') with the Track Encryption Box ('tenc')
as specified in [CENC] Section 6. This enables the subscriber to determine
the encryption parameters (default_isProtected, default_Per_Sample_IV_Size,
default_KID) from the CMAF header.

## ClearKey content protection {#clearkey}

For testing and development scenarios, CMSF supports ClearKey content
protection using the W3C Clear Key key system ([EME] Section 9.1). It
follows the DASH-IF Enhanced Clear Key Content Protection (ECCP) model
([DASHIF-ECCP] Section 11), which signals Clear Key with the DASH-IF
Clear Key system ID ([DASHIF-ECCP] Section 8).

When using ClearKey:

* The `systemID` MUST be set to "e2719d58-a985-b3c9-781a-b030af78d30e".
* The `laURL` field SHOULD contain the URL of a ClearKey license server
  that implements the EME Clear Key license format ([EME] Section 9.1.4).
* The optional `pssh` field SHOULD contain a Base64-encoded PSSH box with
  version 1, the Common SystemID "1077efec-c0b2-4d02-ace3-3c1e52e2fb4b",
  and the KID(s) listed in `defaultKID` ([EME-CENC] Section 4). Clear Key
  implementations use this box when given "cenc" initialization data
  ([EME-CENC] Section 3).
* A subscriber MUST NOT take a PSSH box with the Common SystemID as an
  indication that ClearKey is supported, since such a box can be carried
  for any DRM system ([DASHIF-ECCP] Section 8).

# Catalog Examples

The following section provides non-normative JSON examples of various catalogs
compliant with this draft.


## Simulcast video tracks - 3 alternate video qualities along with audio

This example shows a catalog for a media producer capable of sending 3
time-aligned video tracks for high definition, medium definition and low
definition video qualities, along with an audio track.

~~~json
{
  "version": "draft-02",
  "generatedAt": 1746104606044,
  "tracks":[
    {
      "name": "hd",
      "renderGroup": 1,
      "packaging": "cmaf",
      "isLive": true,
      "targetLatency": 2000,
      "initRef": "init-hd",
      "role": "video",
      "codec":"avc1.640028",
      "width":1920,
      "height":1080,
      "bitrate":5000000,
      "framerate":30,
      "altGroup":1
    },
    {
      "name": "md",
      "renderGroup": 1,
      "packaging": "cmaf",
      "isLive": true,
      "targetLatency": 2000,
      "initRef": "init-md",
      "role": "video",
      "codec":"avc1.64001e",
      "width":720,
      "height":640,
      "bitrate":3000000,
      "framerate":30,
      "altGroup":1
    },
    {
      "name": "sd",
      "renderGroup": 1,
      "packaging": "cmaf",
      "isLive": true,
      "targetLatency": 2000,
      "initRef": "init-sd",
      "role": "video",
      "codec":"avc1.64000d",
      "width":192,
      "height":144,
      "bitrate":500000,
      "framerate":30,
      "altGroup":1
    },
    {
      "name": "audio",
      "renderGroup": 1,
      "packaging": "cmaf",
      "isLive": true,
      "targetLatency": 2000,
      "initRef": "init-audio",
      "role": "audio",
      "codec":"mp4a.40.5",
      "samplerate":48000,
      "channelConfig":"2",
      "bitrate":67071
    }
   ],
  "initDataList": [
    {
      "id": "init-hd",
      "type": "inline",
      "data": "AAAAHGZ0eXBjbWYyAAAAAGNtZjJpc282bXA0MQ..."
    },
    {
      "id": "init-md",
      "type": "inline",
      "data": "AAAAHGZ0eXBjbWYyAAAAAGNtZjJpc282bXA0MQ..."
    },
    {
      "id": "init-sd",
      "type": "inline",
      "data": "AAAAHGZ0eXBjbWYyAAAAAGNtZjJpc282bXA0MQ..."
    },
    {
      "id": "init-audio",
      "type": "inline",
      "data": "AAAAHGZ0eXBjbWYyAAAAAGNtZjJpc282bXA0MQ..."
    }
  ]
}
~~~


## DRM-protected video with audio

This example shows a catalog for a single DRM-protected video track and an
unprotected audio track. The video track is encrypted using CBCS and
references three content protection entries: Widevine, PlayReady, and
FairPlay.

~~~json
{
  "version": "draft-02",
  "generatedAt": 1746104606044,
  "contentProtections": [
    {
      "refID": "1",
      "defaultKID": [
        "01234567-89ab-cdef-0123-456789abcdef"
      ],
      "scheme": "cbcs",
      "drmSystem": {
        "systemID": "edef8ba9-79d6-4ace-a3c8-27dcd51d21ed",
        "laURL": {
          "url": "https://widevine-license.example.com/proxy"
        },
        "pssh": "AAAAP3Bzc2gAAAAA7e+LqXnWSs6jy..."
      }
    },
    {
      "refID": "2",
      "defaultKID": [
        "01234567-89ab-cdef-0123-456789abcdef"
      ],
      "scheme": "cbcs",
      "drmSystem": {
        "systemID": "9a04f079-9840-4286-ab92-e65be0885f95",
        "laURL": {
          "url": "https://playready-license.example.com/auth"
        },
        "pssh": "AAACvnBzc2gAAAAAmgTweZhAQoar..."
      }
    },
    {
      "refID": "3",
      "defaultKID": [
        "01234567-89ab-cdef-0123-456789abcdef"
      ],
      "scheme": "cbcs",
      "drmSystem": {
        "systemID": "94ce86fb-07ff-4f43-adb8-93d2fa968ca2",
        "laURL": {
          "url": "https://fps-license.example.com/api/licenses"
        },
        "certURL": {
          "url": "https://fps-license.example.com/cert"
        }
      }
    }
  ],
  "tracks": [
    {
      "name": "video_protected",
      "packaging": "cmaf",
      "isLive": true,
      "buffers": {"target":1500},
      "role": "video",
      "renderGroup": 1,
      "altGroup": 1,
      "initRef": "1",
      "codec": "avc3.4D401F",
      "framerate": 25,
      "bitrate": 581905,
      "width": 1280,
      "height": 720,
      "contentProtectionRefIDs": ["1", "2", "3"]
    },
    {
      "name": "audio",
      "packaging": "cmaf",
      "isLive": true,
      "buffers": {"target":1500},
      "role": "audio",
      "renderGroup": 1,
      "initRef": "2",
      "codec": "mp4a.40.5",
      "samplerate": 48000,
      "channelConfig": "2",
      "bitrate": 67071
    }
  ],
  "initDataList": [
    {
      "id": "1",
      "type": "inline",
      "data": "AAAAHGZ0eXBjbWYyAAAAAGNtZjJpc282bXA0MQAA..."
    },
    {
      "id": "2",
      "type": "inline",
      "data": "AAAAHGZ0eXBjbWYyAAAAAGNtZjJpc282bXA0MQAA..."
    }
  ]
}
~~~

## ClearKey-protected video

This example shows a catalog using ClearKey content protection following
the ECCP model, suitable for testing and development.

~~~json
{
  "version": "draft-02",
  "generatedAt": 1746104606044,
  "contentProtections": [
    {
      "refID": "1",
      "defaultKID": [
        "01234567-89ab-cdef-0123-456789abcdef"
      ],
      "scheme": "cenc",
      "drmSystem": {
        "systemID": "e2719d58-a985-b3c9-781a-b030af78d30e",
        "laURL": {
          "url": "https://clearkey-server.example.com/clearkey",
          "type": "EME-1.0"
        },
        "pssh": "AAAANHBzc2gBAAAAEHfv7MCyTQKs4..."
      }
    }
  ],
  "tracks": [
    {
      "name": "video",
      "packaging": "cmaf",
      "isLive": true,
      "buffers": {"target":1500},
      "role": "video",
      "renderGroup": 1,
      "initRef": "init-video",
      "codec": "avc1.640028",
      "framerate": 30,
      "bitrate": 5000000,
      "width": 1920,
      "height": 1080,
      "contentProtectionRefIDs": ["1"]
    }
  ],
  "initDataList": [
    {
      "id": "init-video",
      "type": "inline",
      "data": "AAAAHGZ0eXBjbWYyAAAAAGNtZjJpc282bXA0MQAA..."
    }
  ]
}
~~~

## Video with inband event messages

This example shows a catalog with two video tracks in an alternate group and an audio
track. Both video tracks may carry SCTE-35 splice information in binary form, with any
value. Only the "hd" track also declares ID3 timed metadata, with an empty value, so a
subscriber that needs the ID3 data knows to subscribe to "hd". The audio track has no
emsg field.

~~~json
{
  "version": "draft-02",
  "generatedAt": 1746104606044,
  "tracks":[
    {
      "name": "hd",
      "renderGroup": 1,
      "packaging": "cmaf",
      "isLive": true,
      "targetLatency": 2000,
      "initRef": "init-hd",
      "role": "video",
      "codec":"avc1.640028",
      "width":1920,
      "height":1080,
      "bitrate":5000000,
      "framerate":30,
      "altGroup":1,
      "emsg": [
        {
          "schemeIdUri": "urn:scte:scte35:2013:bin"
        },
        {
          "schemeIdUri": "https://aomedia.org/emsg/ID3",
          "value": ""
        }
      ]
    },
    {
      "name": "sd",
      "renderGroup": 1,
      "packaging": "cmaf",
      "isLive": true,
      "targetLatency": 2000,
      "initRef": "init-sd",
      "role": "video",
      "codec":"avc1.64001e",
      "width":640,
      "height":360,
      "bitrate":800000,
      "framerate":30,
      "altGroup":1,
      "emsg": [
        {
          "schemeIdUri": "urn:scte:scte35:2013:bin"
        }
      ]
    },
    {
      "name": "audio",
      "renderGroup": 1,
      "packaging": "cmaf",
      "isLive": true,
      "targetLatency": 2000,
      "initRef": "init-audio",
      "role": "audio",
      "codec":"mp4a.40.2",
      "samplerate":48000,
      "channelConfig":"2",
      "bitrate":128000
    }
   ],
  "initDataList": [
    {
      "id": "init-hd",
      "type": "inline",
      "data": "AAAAHGZ0eXBjbWYyAAAAAGNtZjJpc282bXA0MQ..."
    },
    {
      "id": "init-sd",
      "type": "inline",
      "data": "AAAAHGZ0eXBjbWYyAAAAAGNtZjJpc282bXA0MQ..."
    },
    {
      "id": "init-audio",
      "type": "inline",
      "data": "AAAAHGZ0eXBjbWYyAAAAAGNtZjJpc282bXA0MQ..."
    }
  ]
}
~~~


# Conventions and Definitions

{::boilerplate bcp14-tagged}


# Security Considerations

TODO Security


# IANA Considerations

This document has no IANA actions.


--- back

# Acknowledgments
{:numbered="false"}

TODO acknowledge.
