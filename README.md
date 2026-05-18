# axibator-social-assets

**Partnership announcement automation for X (Twitter) via TinyCommand**

---

## 📋 Repository Purpose

This repository manages partnership announcement posts for X (Twitter). It provides a clean, minimal infrastructure for automating social media announcements using TinyCommand.

No manual posting. No inconsistent captions. Pure automation.

---

## 📂 Folder Structure

```
axibator-social-assets/
│
├── assets/
│   └── partnerships/          # Partnership announcement images (PNG, JPG)
│
├── data/
│   └── partnerships.json      # Registry of partnership announcements
│
├── logs/
│   └── posted.json            # Audit trail of posted announcements
│
├── README.md                  # This file
└── .gitignore                 # Git configuration
```

---

## 🔄 TinyCommand Automation Workflow

The automation pipeline follows this sequence:

### 1. **Read Registry**
TinyCommand reads `data/partnerships.json` to identify pending announcements.

### 2. **Filter Unposted**
Identifies the first entry with `posted: false`.

### 3. **Fetch Asset**
Retrieves the matching image from `assets/partnerships/` using the `filename` field.

### 4. **Post on X**
Publishes the announcement with caption to X (Twitter).

### 5. **Update Audit Trail**
Marks entry as `posted: true` in `logs/posted.json`.

### 6. **Update Registry**
Marks entry as `posted: true` in `data/partnerships.json`.

---

## 📝 Data Schema

### `data/partnerships.json`

```json
[
  {
    "id": "partner-slug-1",
    "filename": "partner-slug-1.png",
    "caption": "Partnership announcement caption text",
    "posted": false,
    "created_at": "2026-05-18T00:00:00Z",
    "posted_at": null
  }
]
```

**Field Descriptions:**
- `id` — Unique identifier (lowercase, hyphens only)
- `filename` — Image filename in `assets/partnerships/` (must match exactly)
- `caption` — X post caption
- `posted` — Boolean flag (false = pending, true = published)
- `created_at` — ISO 8601 timestamp when entry was added
- `posted_at` — ISO 8601 timestamp when post was published (null until posted)

### `logs/posted.json`

```json
[
  {
    "id": "partner-slug-1",
    "posted_at": "2026-05-18T14:30:00Z",
    "post_url": "https://x.com/user/status/1234567890",
    "caption_length": 142
  }
]
```

**Field Descriptions:**
- `id` — Partnership identifier (matches registry)
- `posted_at` — Exact timestamp of publication
- `post_url` — Direct link to published X post
- `caption_length` — Character count of posted caption (for analytics)

---

## ✅ Naming Conventions

### Image Filenames (`assets/partnerships/`)

**Rules:**
- ✅ Lowercase only
- ✅ Hyphens for word separation (no underscores, no spaces)
- ✅ Must exactly match the `filename` field in `partnerships.json`
- ✅ Include file extension (.png, .jpg, .jpeg, .webp)

**Examples:**
- ✅ `acme-corp-partnership.png`
- ✅ `tech-summit-2026.jpg`
- ✅ `series-a-milestone.webp`
- ❌ `Acme_Corp_Partnership.PNG` (uppercase, underscores, wrong case)
- ❌ `acme corp partnership.png` (spaces)

### JSON IDs

**Rules:**
- ✅ Lowercase only
- ✅ Hyphens for word separation
- ✅ Slugified format
- ✅ Match the filename prefix (without extension)

**Examples:**
- `acme-corp-partnership` → filename: `acme-corp-partnership.png`
- `q2-investor-announcement` → filename: `q2-investor-announcement.png`

---

## 🚀 How to Add a New Partnership Announcement

### Step 1: Prepare the Image

1. Place the announcement image in `assets/partnerships/`
2. Filename must be lowercase with hyphens: `partner-name-announcement.png`
3. Supported formats: PNG, JPG, JPEG, WebP
4. Recommended dimensions: 1200×630px (X card optimal)

### Step 2: Register in Partnership Registry

Add entry to `data/partnerships.json`:

```json
{
  "id": "partner-name-announcement",
  "filename": "partner-name-announcement.png",
  "caption": "Your partnership announcement caption here",
  "posted": false,
  "created_at": "2026-05-18T12:00:00Z",
  "posted_at": null
}
```

### Step 3: Commit & Push

```bash
git add assets/partnerships/partner-name-announcement.png
git add data/partnerships.json
git commit -m "Add partnership: partner-name-announcement"
git push origin main
```

### Step 4: TinyCommand Automation Triggers

Once pushed, TinyCommand will automatically:
- Detect the new entry
- Post to X
- Update `logs/posted.json`
- Mark as `posted: true`

---

## 📋 Best Practices

### File Naming
- ✅ Always use lowercase
- ✅ Never use spaces (use hyphens)
- ✅ Never use underscores in filenames
- ✅ Filenames must exactly match JSON `filename` field
- ✅ Use descriptive, meaningful names

### JSON Management
- ✅ Maintain strict JSON syntax (no trailing commas)
- ✅ Use ISO 8601 timestamps (UTC)
- ✅ Keep `posted: false` for pending items
- ✅ Never manually delete entries (archive instead)
- ✅ Use boolean values (`true`/`false`, not `"true"`)

### Image Optimization
- ✅ Keep file sizes under 5MB
- ✅ Use WebP for best compression (fallback to PNG/JPG)
- ✅ Maintain consistent dimensions across announcements
- ✅ Test on X card preview before posting

### Automation Workflow
- ✅ Commit changes in atomic commits (one partnership per commit)
- ✅ Include partnership ID in commit message
- ✅ Push to `main` branch for immediate automation
- ✅ Monitor `logs/posted.json` for audit trail

---

## 🔐 Security & Privacy

- ✅ No sensitive credentials in this repository
- ✅ X API keys stored in environment variables (not in repo)
- ✅ `.gitignore` prevents accidental commits of secrets
- ✅ All entries are public (partnership announcements)

---

## 📊 Monitoring & Auditing

### View Posted Announcements

Check `logs/posted.json` for:
- ✅ Timestamp of publication
- ✅ Direct link to X post
- ✅ Caption character count

### Troubleshooting

| Issue | Solution |
|-------|----------|
| Post not appearing | Check filename matches `filename` field exactly (lowercase, hyphens) |
| Image not found | Verify file exists in `assets/partnerships/` with exact name |
| JSON error | Validate JSON syntax (no trailing commas, proper quotes) |
| Duplicate posts | Check `posted` flag isn't reset in `partnerships.json` |

---

## 🛠️ Technology Stack

- **Automation:** TinyCommand
- **Data Format:** JSON
- **Version Control:** Git
- **Platform:** X (Twitter)

---

## 📞 Support

For issues or questions:
1. Check naming conventions
2. Validate JSON syntax
3. Review audit trail in `logs/posted.json`
4. Check TinyCommand workflow logs

---

**Repository Status:** Production Ready ✅

**Last Updated:** 2026-05-18