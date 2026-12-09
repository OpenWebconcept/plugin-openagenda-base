# Changelog

## 1.2.9 - 2026-12-09

### Fixed
- Past events are unpublished again. Since 1.2.4 the event unpublish date was set before the event's fields were saved, so a new event got none, and saving the event replaced it with the form value (empty, or a `d-m-Y` date the expiration cron can't compare). The unpublish date is now set at the end of the request again, in wp-admin and through the REST API.
- Publishing an event without a start date no longer seems to do nothing: the closed group "Date 1" now opens, so the browser can show that the start date is required.
