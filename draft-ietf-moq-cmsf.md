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
  LOCMAF: I-D.draft-einarsson-moq-locmaf-02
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
  ISOBMFF:
    author:
      - name: International Organization for Standardization
        org: ISO
    title: "Information technology — Coding of audio-visual objects — Part 12:
            ISO base media file format"
    date: 2022-01
    seriesinfo:
      ISO/IEC: 14496-12:2022

informative:
  RFC8126:
  SecureObjects: I-D.draft-jennings-moq-secure-objects
  MVFTS: I-D.draft-ugur-moq-fast-switching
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

For tracks with a packaging value of "cmaf", this document departs from [MSF] in the
following places:

* An MOQT Object carries one or more CMAF chunks rather than a single media sample
  (see {{objectpackaging}}).
* The absence of the encryptionScheme field does not by itself indicate that the
  track is unencrypted (see {{msfencryption}}).

# Packaging of CMAF-compliant content {#cmafpackaging}

This section specifies how CMAF-compliant content is carried over MOQT and signaled
in the catalog. The rules defined below apply to both packaging types registered in
{{catalogdescription}}. The two differ only in how each Object payload is encoded,
and in that "locmaf" tracks always use the "group" stream mapping (see
{{locmafpackaging}}).

## Initialization headers {#initheaders}
A CMAF header is a sequence of CMAF constrained ISO BMFF boxes that do not reference any
media samples, but are associated with a CMAF track and are necessary for initializing
the decoding of the subsequent CMAF fragments.

Every track with a packaging value of "cmaf" MUST carry an "initRef" field ([MSF]
Section 5.2.14) that references an entry in the catalog "initDataList" ([MSF]
Section 5.1.7). The "id" of each initDataList entry MUST be unique across the
initDataList items. Multiple tracks MAY reference the same entry.

CMSF supports two of the initDataList types defined by [MSF] Section 5.1.7:

inline:
: The CMAF header is encoded using [BASE64] and placed in the "data" field of the
  initDataList entry. This type MAY be used for any track role.

track-property:
: The CMAF header is carried as raw binary data in the value of the VIDEO_CONFIG
  (0x0D) or AUDIO_CONFIG (0x0F) Track property, as defined in [MSF] Section 12.2.
  The "data" field of the initDataList entry holds the property type in hex
  notation, i.e. "0x0D" or "0x0F". The publisher MUST include the Track property
  as required by [MSF] Section 12.2.

Tracks with a packaging value of "cmaf" MUST NOT use the "object-property" type.

[MSF] defines VIDEO_CONFIG only for tracks with a role of "video", and AUDIO_CONFIG
only for tracks with a role of "audio". Tracks with any other role, such as
"subtitle" or "caption", MUST use the "inline" type.

A CMAF header MUST remain unchanged for the life of the track. A publisher that
needs a different CMAF header MUST publish a new track.

## Switching sets and tracks {#switchingsets}
This specification defines a direct mapping between CMAF Tracks ([CMAF] Section 3.2.1) and
MOQT tracks ([MoQTransport] Section 2.4).

CMAF switching sets are a set of one or more CMAF tracks ([CMAF] Section 3.2.1), where each
track is an alternative encoding of the same source content and are constrained to enable
seamless track switching ([CMAF] Section 3.3.9).

Each CMAF track in a switching set MUST be transmitted as a separate MOQT Track. The
catalog entry for each of these tracks in the switching set MUST carry an Alternate group
(altGroup) key with a common value.

Tracks in a switching set MUST be time-aligned as defined in [MSF] Section 4.2. In
particular, the render duration of the first media sample contained within the first
MOQT Object of each equally numbered MOQT Group, after decoding, SHOULD have
overlapping presentation time across the tracks of the switching set.

## Object Packaging {#objectpackaging}

The payload of each Object is subject to the following requirements:

* MUST contain at least one Movie Fragment Box (moof) followed by a Media Data
  Box (mdat). This is equivalent to requiring that each Object hold at least one CMAF
  Chunk. The Movie Fragment Box (moof) MUST contain a Movie Fragment Header Box
  (mfhd) and a Track Fragment Box (traf) whose Track Fragment Header Box (tfhd) has
  a track_ID matching that of a Track Box (trak) in the CMAF header.
* MAY contain multiple successive CMAF Chunks.
* MUST contain a single track.

## Group Packaging {#grouppackaging}

Each MOQT Group

* MUST begin with an Object containing a stream access point (SAP) type 1 or 2.
* MUST contain one or more contiguous independently coded sequences of media samples.
* The Group boundary MUST align with a CMAF Fragment boundary. CMAF Fragments and CMAF
  Chunks MUST NOT span Groups.

## Stream mapping {#streammapping}

[MSF] Section 6 states that the mapping of MOQT Objects to MOQT Streams is defined by
the packaging type of each track. For tracks with a packaging value of "cmaf", the
mapping is selected per track using the streamMapping key of the packagingMetadata
field (see {{packagingmetadata}}). The permitted values are:

| streamMapping value |  Description                                                       |
|:====================|:===================================================================|
| group               | All MOQT Objects within a MOQT Group are sent in a single MOQT Subgroup, in Object ID order. Default. |
| object              | Each MOQT Object (one or more CMAF chunks) is sent in its own MOQT Subgroup. |

If the streamMapping key is absent, the value "group" MUST be assumed. A publisher
MUST signal the streamMapping key when the value is not "group".

When the "group" mapping is used, all MOQT Objects SHOULD be placed on MOQT
Subgroup 0. This requirement is inherited from [MSF] Section 6 and is repeated here
for clarity.

When the "object" mapping is used, the Subgroup ID of each MOQT Subgroup MUST be equal to the Object ID of the MOQT Object it carries.

The stream mapping does not change the mapping of CMAF chunks to Objects
({{objectpackaging}}) or of CMAF fragments to Groups ({{grouppackaging}}).

Subscribers MUST support both the "group" and "object" mappings.

All tracks that share an altGroup value MUST use the same streamMapping value, so that
switching between tracks of a switching set never changes the transport mapping. A
publisher that offers the same content with both mappings therefore publishes
separate tracks for each mapping, in separate alternate groups. Since [MSF] requires
all tracks within a render group to share the same targetLatency and buffers values,
those tracks would normally also be placed in separate render groups.

This version of the specification does not define the delivery of "cmaf" Objects in
MOQT datagrams.

## Multi-variant track switching {#mvfts}

Multi-variant fast track switching, as defined in [MSF] Section 4.3 and Section 6.3,
applies to tracks with a packaging value of "cmaf". Background on the technique is
given in [MVFTS]. A publisher using it MUST follow [MSF] Section 4.3, with the
following clarifications:

* The keyframeSpacing field ([MSF] Section 5.2.46) MUST give the number of MOQT
  Objects in each Group of the track. Since a "cmaf" Object can hold more than one
  media sample, this is a count of Objects, not of frames.
* Each Group of the track MUST contain exactly keyframeSpacing Objects.
* All Objects of all tracks in the alternate group MUST have the same media
  duration. Without this, Object counts in tracks with different keyframeSpacing
  values do not correspond to the same media time, and the switch-point calculation
  in [MSF] Section 6.3.2 gives incorrect results. This constrains the duration of
  Objects, not the frame rate of the tracks. For example, a 50 fps track and a
  25 fps track in the same alternate group can meet it by carrying two frames per
  Object in the 50 fps track and one frame per Object in the 25 fps track, so that
  every Object holds 40 ms of media.

## Catalog description {#catalogdescription}

This specification defines two packaging types for CMAF-compliant content, both
registered as "packaging" values extending those defined in [MSF]: "cmaf"
({{cmafpackagingtype}}) for native CMAF chunks, and "locmaf" ({{locmafpackaging}})
for a compact encoding of the same content.

### CMAF packaging type {#cmafpackagingtype}
The "cmaf" packaging value is registered in {{tab-cmaf-packaging}}:

| Name              |   Value         |      Reference        |
|:==================|:================|:======================|
| CMAF              | cmaf            | This RFC              |
{: #tab-cmaf-packaging title="CMAF packaging value"}

Every Track entry in a CMSF catalog carrying CMAF-packaged media data MUST declare a
"packaging" type value of "cmaf".

### Required fields per packaging and role {#requiredfields}
[MSF] Section 5.2.4.1 defines the track fields that are required for each pair of
packaging and role values, and asks specifications defining new packaging values to
extend that table. This specification adds the following rows:

| Packaging | Role             | Also required                                     |
|:==========|:=================|:==================================================|
| cmaf      | audio            | codec, bitrate, samplerate, channelConfig, initRef |
| cmaf      | video            | codec, bitrate, framerate, initRef                |
| cmaf      | audiodescription | codec, samplerate, channelConfig, lang, initRef   |
| cmaf      | signlanguage     | codec, framerate, initRef                         |

The initRef field is required on every track with a packaging value of "cmaf",
including roles not listed above (see {{initheaders}}). The keyframeSpacing field is
additionally required when multi-variant track switching is used (see {{mvfts}}).

### Packaging metadata {#packagingmetadata}
[MSF] Section 5.2.5 defines the packagingMetadata track field, whose permitted keys are
defined by the specification for the packaging value in use. For a packaging value of
"cmaf", the following key is defined:

| Key            | Permitted values  |   Definition          |
|:===============|:==================|:======================|
| streamMapping  | group, object     | {{streammapping}}     |

The packagingMetadata field MAY be omitted when the streamMapping value is "group". It
MUST be present, carrying the streamMapping key, when the streamMapping value is
"object". For example:

~~~json
"packagingMetadata": "streamMapping=object"
~~~

Subscribers MUST ignore any other key, as required by [MSF] Section 5.2.5.

### LOCMAF packaging {#locmafpackaging}
LOCMAF [LOCMAF] is a compact packaging of CMAF-compliant media for MOQT. A LOCMAF
Object carries the same media samples as the equivalent CMAF Chunk, but encodes the
Movie Fragment Box (moof) header as a set of tagged, delta-coded fields. This lets a
receiver either reconstruct the original CMAF Chunk for playback via Media Source
Extensions, or extract the elementary samples directly for playback via WebCodecs.
The Object encoding, the canonical CMAF reconstruction, and the initialization
requirements are specified in [LOCMAF]; this document registers the packaging value
and states how the rules of {{cmafpackaging}} apply to it.

Apart from the encoding of the Object payload and the stream mapping, a LOCMAF track
reuses the packaging defined in {{cmafpackaging}} unchanged. In particular:

* the switching-set, Object, and Group packaging requirements defined above apply
  to each LOCMAF Object as the CMAF Chunk it reconstructs to;
* the CMAF header is carried in the catalog exactly as for CMAF tracks, as an
  initDataList entry referenced from the track by "initRef" (see {{initheaders}});
  a "cmaf" track and a "locmaf" track wrapping the same source MAY reference the
  same initDataList entry;
* content protection is signaled exactly as for CMAF tracks, via the root-level
  "contentProtections" array referenced by "contentProtectionRefIDs"
  (see {{contentprotection}}); and
* a "locmaf" track MAY carry any track field that a "cmaf" track may carry, with
  the same meaning, and the requirements that this document places on "cmaf"
  tracks apply to "locmaf" tracks too. This includes the required fields per role
  ({{requiredfields}}), multi-variant track switching ({{mvfts}}), where
  keyframeSpacing counts LOCMAF Objects, the relationship to the MSF encryption
  fields ({{msfencryption}}), and the emsg field ({{emsgfield}}).

Stream mapping is the exception. No streamMapping key is defined for the "locmaf"
packaging value. A LOCMAF Object can be coded as a delta against the Objects before
it in its Group, so a "locmaf" track always sends all Objects of a Group in a single
MOQT Subgroup, as the "group" mapping does ({{streammapping}}). Since all tracks that
share an altGroup value use the same streamMapping value, a "locmaf" track can share
an altGroup value only with "cmaf" tracks that use the "group" mapping.

The "locmaf" packaging value is registered in {{tab-locmaf-packaging}}:

| Name              |   Value         |      Reference        |
|:==================|:================|:======================|
| LOCMAF            | locmaf          | [LOCMAF]              |
{: #tab-locmaf-packaging title="LOCMAF packaging value"}

Every Track entry in a CMSF catalog carrying LOCMAF-packaged media data MUST declare
a "packaging" type value of "locmaf".

The LOCMAF Object encoding is versioned independently of the CMSF catalog "version".
A "locmaf" track MUST carry the "packagingMetadata" field defined in [MSF], with a
"version" key holding the track's LOCMAF packaging version. For example, a track
using LOCMAF version 0.4 carries a "packagingMetadata" value of "version=0.4". The
"version" key, any further keys for the "locmaf" packaging value, and how a
subscriber handles a version it does not support are defined in [LOCMAF].

See {{cmaf-locmaf-example}} for a catalog example that offers the same source
under both "cmaf" and "locmaf" packaging, sharing initialization data.

### Max SAP starting types
This specification adds two track-level catalog fields, as defined in
{{tab-sap-fields}}:

| Field                       |  Name                  |           Definition      |
|:============================|:=======================|:==========================|
| Max Group SAP starting type | maxGrpSapStartingType  | {{maxgrpsapstartingtype}} |
| Max Object SAP starting type| maxObjSapStartingType  | {{maxobjsapstartingtype}} |
{: #tab-sap-fields title="CMAF SAP starting-type fields"}

#### Max Group SAP starting type {#maxgrpsapstartingtype}
Location: T    Required: Optional   JSON Type: Number

A number indicating the maximum SAP type the MOQT Groups in the track start with.

#### Max Object SAP starting type {#maxobjsapstartingtype}
Location: T    Required: Optional   JSON Type: Number

A number indicating the maximum SAP type the MOQT Objects in the track start with.

### Inband event messages {#emsg}
CMAF fragments may carry Event Message boxes (emsg) [CMAF], which convey timed metadata
such as ad insertion cues or ID3 tags in-band with the media. This specification adds one
track-level catalog field, as defined in {{tab-emsg-field}}, that tells a subscriber
about event messages a track may carry:

| Field                  |  Name       |           Definition      |
|:=======================|:============|:==========================|
| Inband event messages  | emsg        | {{emsgfield}}             |
{: #tab-emsg-field title="Inband event messages field"}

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

* The emsg field MUST NOT be present on a track whose packaging value is neither
  "cmaf" nor "locmaf".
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
CMSF defines a special instance of an Event Timeline track ([MSF] Section 8), termed the
SAP Type timeline track. Its purpose is to convey information about the distribution of
Stream Access Point types and their associated presentation times.

In the SAP Type timeline JSON payload:

* The index reference MUST be 'L' for Location.
* The data field is a JSON Array containing two integers. The first integer defines SAP type
  with an allowed value of 0,1,2 or 3. The value 0 indicates that the Object does not start
  with an ISOBMFF stream access point. The value equal to 1, 2, or 3 indicates that the Object
  begins with a stream access point of SAP type 1, 2, or 3, respectively. When the Object is
  the first Object in the Group, the value MUST be equal to 1 or 2. The second integer defines
  a media presentation time, expressed as the floor in integral milliseconds. This matches the
  precision of the media timeline defined in [MSF] Section 7.1.1. When the SAP type is 1, 2
  or 3, the second integer is T_SAP ([ISOBMFF] Annex I) of the stream access point that
  starts the Object, i.e. the earliest presentation time T such that all media samples with a
  presentation time of T or later can be correctly decoded when decoding starts at that stream
  access point. A subscriber joining at that Object can start presentation at T_SAP. For SAP
  types 1 and 2,
  T_SAP is equal to T_EPT of the stream access point. When the SAP type is 0, the second
  integer is the earliest presentation time of all media samples in the Object.

No header data is defined for this event type. Publishers MUST NOT send the
MSF_EVENT_TIMELINE_HEADER Track property ([MSF] Section 12.3.1) on a SAP Type timeline
track, and subscribers MUST ignore it if present.

### SAP Type timeline catalog requirements
In the catalog, the SAP Type timeline track:

* MUST include a 'packaging' value of 'eventtimeline'.
* MUST include an 'eventType' value of 'org.ietf.moq.cmsf.sap'.
* MUST include a 'depends' field ([MSF] Section 5.2.15) holding exactly one String
  element, which is the name of the media track whose Objects the timeline describes.
  Since the Locations in the timeline refer to Groups and Objects of that track, a SAP
  Type timeline track describes exactly one media track.

### SAP Type timeline updating
[MSF] Section 8.4 states that the mapping of Event Timeline payloads to MOQT Groups is
defined by the eventType. For the 'org.ietf.moq.cmsf.sap' event type, the timeline is
consumed as a sequence:

* The publisher SHOULD publish an independent timeline in the first Object of each
  Group of the SAP Type timeline track. The independent timeline SHOULD contain the
  records for all Objects of the media track that are accessible at that point.
* The publisher MAY publish incremental updates in the second and subsequent Objects
  of each Group. An incremental update contains only the records added since the
  previous Object of that Group.
* If the media track carries an accessibleWindowTime field ([MSF] Section 5.2.45), the
  publisher SHOULD NOT include records for Objects outside that window, and
  subscribers MUST apply the window before requesting Objects based on the timeline.

### SAP-type timeline track example
This shows an example of 30-fps HEVC-encoded content with one frame per Object, in which
each 4 s Group is one CMAF fragment that begins with SAP-type 2 (i.e., the first picture in
the Group is an IDR picture, while there may be one or more pictures following the IDR
picture in decoding order but preceding it in output order). After 2 seconds in each Group,
at Object 60, the encoder starts a new coded video sequence with a second IDR picture, which
is also a SAP of type 2. A CMAF fragment may contain more than one coded video sequence, so
this stays within the fragment, and a subscriber joining at Object 60 starts on a sync
sample. For each record, the second integer is T_SAP: since the leading pictures that are
presented before each IDR picture follow it in decoding order, T_SAP is earlier than the
presentation time of the IDR picture itself.

A SAP of type 3, such as an HEVC CRA picture, is also permitted after the first Object of a
Group. A subscriber joining there starts on a sample that is not a sync sample, which some
players cannot use as a starting point.

~~~json
[
    {
        "L": [0,0],
        "data": [2,0]
    },
    {
        "L": [0,60],
        "data": [2,2000]
    },
    {
        "L": [1,0],
        "data": [2,4000]
    },
    {
        "L": [1,60],
        "data": [2,6000]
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
using MoQ Secure Objects [SecureObjects], CMSF uses ISO Common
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

## Relationship to MSF encryption fields {#msfencryption}

For tracks with a packaging value of "cmaf":

* Common Encryption is signaled only by the contentProtectionRefIDs field (see
  {{contentprotectionrefids}}). The encryptionScheme field ([MSF] Section 5.2.38)
  MUST NOT be used to signal Common Encryption.
* The encryptionScheme field, and its associated cipherSuite, keyId and trackBaseKey
  fields ([MSF] Section 4.4.1), signal only an object-level scheme, such as MoQ Secure
  Objects [SecureObjects], applied to the MOQT Object payload.
* The two mechanisms are independent and MAY be used together on the same track. In
  that case the subscriber first removes the object-level protection, as signaled by
  encryptionScheme, and then processes the resulting CENC-protected CMAF chunks.
* A track is unencrypted only when both the encryptionScheme and the
  contentProtectionRefIDs fields are absent. This replaces, for "cmaf" tracks, the
  statement in [MSF] Section 5.2.38 that the absence of encryptionScheme means the
  track content is unencrypted.

## Content Protection catalog fields

Content protection information is signaled in the catalog at two levels:
a root-level `contentProtections` array containing DRM system descriptions,
and track-level references to those descriptions.

This specification adds the following root-level catalog field:

| Field               |  Name                  |  Definition               |
|:====================|:=======================|:==========================|
| Content Protections | contentProtections     | {{contentprotections}}    |

and the following track-level catalog field:

| Field                             |  Name                    |  Definition                   |
|:==================================|:=========================|:==============================|
| Content Protection Reference IDs  | contentProtectionRefIDs  | {{contentprotectionrefids}}   |

### Content Protections {#contentprotections}
Location: R    Required: Optional   JSON Type: Array

A JSON array of Content Protection objects at the root level of the catalog.
Each object describes a single DRM system configuration. Content protection
information MUST NOT be duplicated at the track level; all tracks reference
the root-level entries.

Each Content Protection object (Location: CP) contains the following fields:

| Field         |  Name         |  Definition       |
|:==============|:==============|:==================|
| Reference ID  | refID         | {{refid}}         |
| Default KIDs  | defaultKID    | {{defaultkid}}    |
| Scheme        | scheme        | {{scheme}}        |
| DRM System    | drmSystem     | {{drmsystem}}     |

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
entry. It (Location: DS) contains the following fields:

| Field              |  Name        |  Definition       |
|:===================|:=============|:==================|
| System ID          | systemID     | {{systemid}}      |
| License URL        | laURL        | {{laurl}}         |
| Certificate URL    | certURL      | {{certurl}}       |
| Authorization URL  | authzURL     | {{authzurl}}      |
| PSSH               | pssh         | {{pssh}}          |
| Robustness         | robustness   | {{robustness}}    |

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
Encryption. See {{msfencryption}} for how this field relates to the
encryptionScheme field.

## Initialization data for protected tracks {#protectedinit}

For protected CMAF tracks, the CMAF header, however it is carried (see
{{initheaders}}), MUST include the Protection Scheme Information Box ('sinf')
containing the Scheme Type Box ('schm') and Scheme Information Box ('schi') with
the Track Encryption Box ('tenc') as specified in [CENC] Section 6. This enables
the subscriber to determine the encryption parameters (default_isProtected,
default_Per_Sample_IV_Size, default_KID) from the CMAF header.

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
definition video qualities, along with an audio track. No track carries a
packagingMetadata field, so all tracks use the default "group" stream mapping.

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
      "codec":"avc1.64001f",
      "width":1280,
      "height":720,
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

## Low-latency tracks with per-Object stream mapping and multi-variant switching

This example shows three video tracks in one alternate group, each using the
"object" stream mapping so that every CMAF chunk travels in its own MOQT Subgroup.
Each Object holds a single-frame CMAF chunk at 30 fps, so all Objects in the
alternate group have the same duration. The tracks have dissimilar Group lengths
and use multi-variant track switching:

* "hd" uses 6 s Groups with one GOP each (keyframeSpacing 180).
* "md" uses 2 s Groups with one GOP each (keyframeSpacing 60).
* "sd" uses 1 s Groups with one GOP each (keyframeSpacing 30).

The audio track is not in the alternate group and uses the default "group" mapping.

~~~json
{
  "version": "draft-02",
  "generatedAt": 1746104606044,
  "tracks":[
    {
      "name": "hd",
      "renderGroup": 1,
      "packaging": "cmaf",
      "packagingMetadata": "streamMapping=object",
      "isLive": true,
      "targetLatency": 800,
      "initRef": "init-hd",
      "role": "video",
      "codec":"avc1.640028",
      "width":1920,
      "height":1080,
      "bitrate":5000000,
      "framerate":30,
      "maxGopDuration":6000,
      "maxGroupDuration":6000,
      "keyframeSpacing":180,
      "altGroup":1
    },
    {
      "name": "md",
      "renderGroup": 1,
      "packaging": "cmaf",
      "packagingMetadata": "streamMapping=object",
      "isLive": true,
      "targetLatency": 800,
      "initRef": "init-md",
      "role": "video",
      "codec":"avc1.64001f",
      "width":1280,
      "height":720,
      "bitrate":3000000,
      "framerate":30,
      "maxGopDuration":2000,
      "maxGroupDuration":2000,
      "keyframeSpacing":60,
      "altGroup":1
    },
    {
      "name": "sd",
      "renderGroup": 1,
      "packaging": "cmaf",
      "packagingMetadata": "streamMapping=object",
      "isLive": true,
      "targetLatency": 800,
      "initRef": "init-sd",
      "role": "video",
      "codec":"avc1.64001e",
      "width":640,
      "height":360,
      "bitrate":800000,
      "framerate":30,
      "maxGopDuration":1000,
      "maxGroupDuration":1000,
      "keyframeSpacing":30,
      "altGroup":1
    },
    {
      "name": "audio",
      "renderGroup": 1,
      "packaging": "cmaf",
      "isLive": true,
      "targetLatency": 800,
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

## Video with a SAP Type timeline

This example shows a catalog with an HEVC video track, an audio track, and a SAP
Type timeline track describing the video track. The video track defines a 5 minute
accessible window, which also bounds the records of the SAP Type timeline.

~~~json
{
  "version": "draft-02",
  "generatedAt": 1746104606044,
  "tracks":[
    {
      "name": "video",
      "renderGroup": 1,
      "packaging": "cmaf",
      "isLive": true,
      "targetLatency": 2000,
      "accessibleWindowTime": 300000,
      "initRef": "init-video",
      "role": "video",
      "codec":"hvc1.1.6.L123.B0",
      "width":1920,
      "height":1080,
      "bitrate":4000000,
      "framerate":30,
      "maxGrpSapStartingType":2,
      "maxObjSapStartingType":2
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
    },
    {
      "name": "video-sap",
      "packaging": "eventtimeline",
      "role": "eventtimeline",
      "isLive": true,
      "eventType": "org.ietf.moq.cmsf.sap",
      "mimeType": "application/json",
      "depends": ["video"]
    }
   ],
  "initDataList": [
    {
      "id": "init-video",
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

Both tracks carry their CMAF header in a Track property ("track-property" type):
VIDEO_CONFIG for the video track and AUDIO_CONFIG for the audio track.

~~~json
{
  "version": "draft-02",
  "generatedAt": 1746104606044,
  "contentProtections": [
    {
      "refID": "widevine",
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
      "refID": "playready",
      "defaultKID": [
        "01234567-89ab-cdef-0123-456789abcdef"
      ],
      "scheme": "cbcs",
      "drmSystem": {
        "systemID": "9a04f079-9840-4286-ab92-e65be0885f95",
        "laURL": {
          "url": "https://playready-license.example.com/auth"
        },
        "pssh": "AAACvnBzc2gAAAAAmgTweZhAQoar...",
        "robustness": "3000"
      }
    },
    {
      "refID": "fairplay",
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
      "initRef": "init-video",
      "codec": "avc3.4D401F",
      "framerate": 25,
      "bitrate": 581905,
      "width": 1280,
      "height": 720,
      "contentProtectionRefIDs": ["widevine","playready","fairplay"]
    },
    {
      "name": "audio",
      "packaging": "cmaf",
      "isLive": true,
      "buffers": {"target":1500},
      "role": "audio",
      "renderGroup": 1,
      "initRef": "init-audio",
      "codec": "mp4a.40.5",
      "samplerate": 48000,
      "channelConfig": "2",
      "bitrate": 67071
    }
  ],
  "initDataList": [
    {
      "id": "init-video",
      "type": "track-property",
      "data": "0x0D"
    },
    {
      "id": "init-audio",
      "type": "track-property",
      "data": "0x0F"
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
      "refID": "clearkey",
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
      "contentProtectionRefIDs": ["clearkey"]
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

## CMAF and LOCMAF variants sharing initialization data {#cmaf-locmaf-example}

This example shows a catalog that offers the same English AAC 96kbps audio
media with both "cmaf" and "locmaf" low-latency packaging for 1s groups.
They both refer to the same initDataList entry ("init-audio") and declare
the same language.

When packaging each audio frame as a CMAF chunk, there is a packaging
overhead of ~40kbps for "cmaf" packaging, but only ~1kbps for "locmaf".
The "audio-locmaf" track therefore announces a bitrate of 97kbps compared
to 136kbps for "audio-cmaf". The "locmaf" track additionally carries its
LOCMAF packaging version in the "packagingMetadata" field.

A subscriber selects whichever packaging it supports.

~~~json
{
  "version": "draft-02",
  "generatedAt": 1746104606044,
  "tracks": [
    {
      "name": "audio-cmaf",
      "renderGroup": 1,
      "packaging": "cmaf",
      "isLive": true,
      "targetLatency": 200,
      "initRef": "init-audio",
      "role": "audio",
      "codec": "mp4a.40.2",
      "samplerate": 48000,
      "channelConfig": "2",
      "lang": "en",
      "bitrate": 136000,
      "altGroup": 1
    },
    {
      "name": "audio-locmaf",
      "renderGroup": 1,
      "packaging": "locmaf",
      "packagingMetadata": "version=0.4",
      "isLive": true,
      "targetLatency": 200,
      "initRef": "init-audio",
      "role": "audio",
      "codec": "mp4a.40.2",
      "samplerate": 48000,
      "channelConfig": "2",
      "lang": "en",
      "bitrate": 97000,
      "altGroup": 1
    }
  ],
  "initDataList": [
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

CMSF inherits the security considerations of [MSF] Section 13, which in turn
inherits those of [MoQTransport]. This section describes additional
considerations that apply to CMSF.

Catalog integrity:
: The CMSF catalog carries content protection signaling, including license,
  certificate and authorization URLs and PSSH data. An attacker able to modify
  a catalog in transit or in a relay cache could redirect license or
  authorization requests, together with any tokens or client data they carry,
  to an endpoint of the attacker's choosing, or could remove or alter content
  protection references. The catalog protections recommended in [MSF]
  Section 13.1 apply. Subscribers SHOULD only send license, certificate and
  authorization requests over HTTPS. DRM license servers need to authenticate
  the requests they receive, rather than rely on the catalog to restrict
  access.

Exposure of DRM signaling:
: Catalogs are routinely cached and forwarded by relays. The content protection
  fields defined in {{contentprotection}} do not carry content keys, but they
  reveal which DRM systems, key IDs and license services protect the content.
  Publishers that need to keep this information from relays SHOULD protect the
  catalog end-to-end, as described in [MSF] Section 13.1.

Scope of Common Encryption:
: [CENC] protects media sample data only. The CMAF boxes that describe the
  samples, such as 'moof', 'traf' and 'trun', remain in the clear, as do the
  sizes and timing of Objects and the data in a SAP Type timeline track. These
  reveal information about the content to any party on the path, including
  relays. Where this is a concern, CMSF tracks can additionally be protected at
  the Object level, as described in {{msfencryption}}.

Initialization data in properties:
: A CMAF header carried with the "track-property" type
  (see {{initheaders}}) is not protected by [CENC], and it is not encrypted by
  [SecureObjects], which encrypts only the Object payload and private
  properties. Unless the property is otherwise integrity protected, a relay
  able to alter it could change the encryption parameters or 'pssh' data presented to the
  subscriber's DRM system, causing playback failure or license requests for
  unintended keys. Subscribers SHOULD treat CMAF headers received in properties
  as untrusted input, in the same way as catalog fields.

ClearKey:
: With ClearKey content protection ({{clearkey}}), content keys are delivered to
  and handled by the application, not by a protected Content Decryption Module.
  ClearKey therefore provides no protection against a client that is able to
  observe application memory, and MUST NOT be used where commercial-grade
  content protection is required. It is intended for testing and development
  only.

Resource exhaustion:
: The "object" stream mapping ({{streammapping}}) opens one MOQT Subgroup, and
  hence one stream, per Object. For tracks with short Objects this can create
  a large number of concurrent streams at relays and subscribers. The resource
  exhaustion considerations of [MSF] Section 13.7 apply, and relays and
  subscribers SHOULD apply limits on concurrent streams.


# IANA Considerations

This document requests IANA to register the following entry in the "MSF Event
Timeline Types" registry established by [MSF] Section 14.2, according to the
Expert Review policy [RFC8126]:

* Event Type: org.ietf.moq.cmsf.sap
* Description: SAP Type timeline. Conveys the Stream Access Point type and
  associated presentation time of each Object of a CMAF-packaged media track.
* Change Controller: IETF
* Specification: This document, {{saptypetimeline}}

[MSF] does not establish a registry of packaging values or of packagingMetadata
keys. The "cmaf" and "locmaf" packaging values, and the "streamMapping"
packagingMetadata key for "cmaf", are defined directly by this document, and require
no IANA action. The "version" packagingMetadata key for "locmaf" is defined by
[LOCMAF]. This document defines no new MSF Property Types.


--- back

# Change Log
{:numbered="false"}

RFC Editor's Note: Please remove this section prior to publication of a final version of this document.

## Since draft-ietf-moq-cmsf-02
{:numbered="false"}

* Registered the "locmaf" packaging value, which references [LOCMAF] for the Object
  encoding. A "locmaf" track follows the rules for "cmaf" tracks and may carry the
  same track fields, but always uses the "group" stream mapping. Added a catalog
  example with "cmaf" and "locmaf" tracks sharing initialization data.

## Since draft-ietf-moq-cmsf-01
{:numbered="false"}

* Aligned with [MSF] draft-02, [MoQTransport] draft-23 and [LOC] draft-05, and
  updated all section references to those drafts. The "version" field in all catalog
  examples is now "draft-02".
* Added a list of the places where CMSF departs from [MSF].
* Initialization headers: initRef is now required on every "cmaf" track. CMAF headers
  may be carried with the "inline" or "track-property" initDataList types, but not
  "object-property". A CMAF header must remain unchanged for the life of a track.
* Switching sets: time alignment now follows [MSF] Section 4.2.
* Added the required catalog fields for each "cmaf" packaging and role pair.
* Added stream mapping, signaled with the new "streamMapping" packagingMetadata key.
  It selects either one Subgroup per Group ("group", the default) or one Subgroup per
  Object ("object").
* Added rules for using multi-variant track switching with "cmaf" tracks.
* Added the "emsg" track field, which signals the Event Message boxes that a track
  may carry.
* SAP Type timeline: the time value is now T_SAP for SAP types 1–3, or the earliest
  presentation time of samples for SAP type 0, expressed as the floor in milliseconds.
  Added catalog requirements and update rules. Corrected the example so that its mid-Group
  join point is an IDR picture (SAP type 2).
* Added a section on URL usage for CMSF catalogs.
* Content protection:
  * Defined how contentProtectionRefIDs relates to the MSF encryptionScheme field.
    CENC and object-level encryption may be used together on the same track.
  * Changed the ClearKey system ID to the DASH-IF Clear Key system ID
    "e2719d58-a985-b3c9-781a-b030af78d30e".
  * Corrected the cbcs rationale.
* Added Security Considerations.
* IANA Considerations: requested registration of the "org.ietf.moq.cmsf.sap" event timeline type.
* Examples: corrected the resolution of the "md" track in the simulcast example.
  Added examples for low-latency per-Object stream mapping with multi-variant
  switching, a SAP Type timeline catalog, and inband event messages. Corrected IDs
  in the DRM and ClearKey examples.
* Added normative reference [ISOBMFF] and informative references [SecureObjects],
  [MVFTS] and [RFC8126].
* Editorial fixes throughout.

# Acknowledgments
{:numbered="false"}

The author would like to thank Gwendal Simon, Torbjörn Einarsson and Ye-Kui Wang
for their reviews and contributions to this document.
