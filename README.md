# Access Automation Tool

A PowerShell WinForms tool I built to speed up shared-folder access requests at the help desk.

> This is a write-up only. The code isn't public because it's built for my employer's environment.

## The problem

Granting someone access to a shared folder usually means finding out who owns it, getting their approval, and adding the user to the right Active Directory group. None of it is hard, but done by hand it's slow and easy to get wrong, especially when one request covers several folders and the paths are written in different ways.

## What the tool does

- **Cleans up folder paths** so different ways of writing the same path resolve to one folder
- **Looks up the owner and AD group** for each folder from a reference list
- **Drafts approval emails**, combining folders that share an owner into a single email
- **Adds the user to the AD group** once approval is in

## How it's evolved

Started in April 2026 as a simple lookup script. Over about 15 versions it gained a GUI, grouped emails and AD group adds.

## What's next

- [ ] Distribution list lookups and adds
- [ ] Backup owner support
- [ ] Reading the reference list directly from SharePoint
- [ ] Turning it into a launcher for other help desk scripts

## Built with

PowerShell · Windows Forms · Active Directory module · Excel
