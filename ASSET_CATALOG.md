# Social Asset Catalog

Use this file to make the media library searchable without duplicating large media files.

## Catalog entry

Add one entry for each asset that is ready for reuse.

| Field | Description |
| --- | --- |
| File | Exact path and filename in this repository |
| Type | Logo, gameplay, screenshot, bug footage, video, or other |
| Project | Project the asset demonstrates |
| Platform | Instagram, YouTube, website, or other intended destination |
| Aspect ratio | For example, 9:16, 1:1, or 16:9 |
| Status | Draft, approved, published, or archived |
| Notes | Context, limitations, or required attribution |

## Entry template

Copy this block for each new asset:

```yaml
file: "path/to/asset.ext"
type: "screenshot"
project: ""
platforms: []
aspect_ratio: ""
status: "draft"
notes: ""
```

## Accuracy rules

- Use the exact filename and path; do not list files that are not present.
- Describe only what the asset actually shows.
- Mark unreviewed material as draft.
- Do not label mockups as real product screenshots.
- Keep official branding unchanged.
