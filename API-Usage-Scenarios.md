# API Usage Scenarios

Three ways to use the Indigenous Crafts REST API, two of them on the practice status of crafts added after the MVP (FR-30). Every response uses the envelope `{"success", "data", "message"}`; the full reference, with examples for the main endpoints, is the [Swagger UI](https://indigenous-crafts-api.onrender.com/api/docs/) and [`docs/openapi.yaml`](https://github.com/OlcayISIK/SWE573-SoftwareDevelopmentPratice/blob/main/docs/openapi.yaml).

The responses below were captured from the pre-release v0.9 running locally with the sample crafts, and are cut after 20 lines. Ids and times differ on the live site.

```bash
API=https://indigenous-crafts-api.onrender.com/api/v1
# A user's access token: POST $API/auth/token/ with {"email": "...", "password": "..."} returns data.access.
TOKEN=...
```

## 1. A user reports a craft's practice status with a source

**Endpoint:** `POST /crafts/{id}/practice-status/proposals/` (registered user with a verified email, not the craft's author)

Ayşe thinks Ebru marbled paper, marked as unknown, is still practiced, and reports it with the UNESCO listing as the source, so an admin can review it.

```bash
curl -X POST "$API/crafts/18/practice-status/proposals/"   -H "Authorization: Bearer $TOKEN"   -H "Content-Type: application/json"   -d '{
        "practice_status": "living",
        "source": "UNESCO Representative List of the Intangible Cultural Heritage of Humanity: Ebru, Turkish art of marbling (2014), https://ich.unesco.org/en/RL/ebru-turkish-art-of-marbling-00644",
        "note": "Ebru is taught and practiced in workshops across Turkey."
      }'
```

Response `201 Created`:

```json
{
  "success": true,
  "data": {
    "id": 1,
    "craft": 18,
    "practice_status": "living",
    "source": "UNESCO Representative List of the Intangible Cultural Heritage of Humanity: Ebru, Turkish art of marbling (2014), https://ich.unesco.org/en/RL/ebru-turkish-art-of-marbling-00644",
    "note": "Ebru is taught and practiced in workshops across Turkey.",
    "status": "open",
    "created_at": "2026-12-04T13:13:20.250433Z"
  },
  "message": "OK"
}
```

A second open report from the same user on the same craft returns `409 Conflict`, and a report without a source or a note returns `400` with the field error.

## 2. An admin accepts the report

**Endpoint:** `POST /moderation/status-proposals/{id}/actions/` (admin)

The admin accepts Ayşe's report, which sets the craft's practice status and source to the reported ones, records the change, notifies Ayşe of the decision, and notifies every user who favorited the craft.

```bash
curl -X POST "$API/moderation/status-proposals/1/actions/"   -H "Authorization: Bearer $ADMIN_TOKEN"   -H "Content-Type: application/json"   -d '{
        "action": "approved",
        "reason": "UNESCO lists ebru as a living tradition."
      }'
```

Response `200 OK`:

```json
{
  "success": true,
  "data": {
    "id": 1,
    "craft": {
      "id": 18,
      "name": "Ebru marbled paper",
      "status": "published",
      "is_deleted": false,
      "practice_status": "living",
      "practice_status_source": "UNESCO Representative List of the Intangible Cultural Heritage of Humanity: Ebru, Turkish art of marbling (2014), https://ich.unesco.org/en/RL/ebru-turkish-art-of-marbling-00644"
    },
    "proposer": {
      "id": 11,
      "display_name": "Ayşe Demir"
    },
    "practice_status": "living",
    "source": "UNESCO Representative List of the Intangible Cultural Heritage of Humanity: Ebru, Turkish art of marbling (2014), https://ich.unesco.org/en/RL/ebru-turkish-art-of-marbling-00644",
    "note": "Ebru is taught and practiced in workshops across Turkey.",
    "status": "approved",
  ...
```

`"action": "rejected"` leaves the craft as it was. A report is reviewed once; reviewing it again returns `409 Conflict`. A user who favorited the craft now finds a `practice_status_changed` notification at `GET /me/notifications/`, with `"data": {"old_status": "unknown", "practice_status": "living"}`.

## 3. A guest searches in Turkish for crafts still practiced

**Endpoint:** `GET /crafts/?search=…&practice_status=…` (public, no token)

A guest searches for "halı" (Turkish for carpet) among living crafts; the search also matches the other names of craft types, so it finds carpets whose texts never say "halı".

```bash
curl -G "$API/crafts/"   --data-urlencode "search=halı"   --data-urlencode "practice_status=living"   --data-urlencode "pageSize=20"
```

Response `200 OK`:

```json
{
  "success": true,
  "data": {
    "items": [
      {
        "id": 40,
        "name": "Yağcıbedir carpet",
        "category": {
          "id": 2,
          "name": "Textiles",
          "slug": "textiles",
          "icon": "spool",
          "description": "Cloth and objects made from fibres by spinning, weaving, knotting, felting, dyeing or stitching.",
          "user_added": false,
          "added_by_me": false
        },
        "craft_type": {
          "added_by_me": false,
          "id": 6,
          "name": "Carpet",
  ...
```

`GET /crafts/search-terms/?search=halı` says which items the word also matched (here the craft types Carpet and Kilim), and `exact=true` turns this off.
