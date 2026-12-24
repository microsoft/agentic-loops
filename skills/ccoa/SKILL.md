---
name: ccoa
description: Show the active and upcoming Azure CCOA (Critical Change Only Advisory) windows from https://aka.ms/CCOASchedule. Use /ccoa before you plan or approve a production change.
---

# /ccoa

[CCOA schedule](https://aka.ms/CCOASchedule) is the source of truth. Resolve it on each run. Do not
use a copy, a cached schedule, or a secondary document. If a step fails, report the step and the
error. Do not guess the schedule.

## 1. Find the page

Follow the redirects from `https://aka.ms/CCOASchedule`. Stop at the eng.ms URL, before the
`login.microsoftonline.com` redirect:

```powershell
curl.exe -s -o NUL -w '%{redirect_url}' <url>
```

The page name is the last path segment without `.html`, for example `schedule`.

## 2. Find the source file

The eng.ms page needs a browser sign-in. Read its Markdown source in Azure DevOps.

- Token: `az account get-access-token --resource 499b84ac-1321-427f-aa17-267ca6975798`.
- Search: `POST https://almsearch.dev.azure.com/msazure/_apis/search/codesearchresults?api-version=7.1`
  with the body `{"searchText": "\"Shortcut to this page\" \"aka.ms/CCOASchedule\" ext:md", "$top": 100}`.
- Keep the result with a file name equal to the page name and a path not under `/_ARCHIVE/`.
  Exactly one result must remain.

## 3. Read the schedule

`GET https://dev.azure.com/msazure/<project>/_apis/git/repositories/<repo>/items?path=<path>&versionDescriptor.version=<branch>&$format=text&api-version=7.1`

The response is bytes. Decode them as UTF-8. Read the table in the `## Planned CCOA Schedule`
section. Then read the notes below it.

## 4. Report

- Use the current UTC time. A window is `Active` if it started and did not end. It is `Upcoming`
  if it starts in 14 days or less. Do not show past windows.
- Show each `Active` and `Upcoming` window: name, start and end in UTC, and clouds.
- If a window is `Active`, tell the human that production changes need a CCOA exception.
- Show the excluded regions and the scope notes.
- Link to the source file.
