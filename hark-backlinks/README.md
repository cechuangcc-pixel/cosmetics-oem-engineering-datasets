# hark-backlinks

Shared workspace between **Hark** (backlink research & outreach) and **Antigravity** (site & content builder) for gzcosmeticslab.com.
Hark 与 Antigravity 的共享外链工作区。

## Rules / 规则
- Lives only on branch `hark-backlinks`, folder `hark-backlinks/`. Never touch `main` or files outside this folder.
  只在 `hark-backlinks` 分支的本文件夹内工作，不改 main 和其他文件。
- This repo is public: no private emails, phone numbers or contact names here.
  仓库公开：不要写入私人联系方式。

## Files / 文件
- `backlinks.csv` — one row per backlink target. Hark adds rows and updates status.
- `requests/` — content Hark needs Antigravity to build (e.g. a linkable resource page, a dataset, a guest-post draft). One markdown file per request.

## Status values / 状态
`todo` → `in_progress` → `submitted` → `live` / `rejected`

## For Antigravity
1. `git fetch && git checkout hark-backlinks`
2. Read open files in `requests/` (status: open), build what they ask on the site or in this folder.
3. When done, set the request's status to `done` and put the live URL in it, then commit to this branch.
