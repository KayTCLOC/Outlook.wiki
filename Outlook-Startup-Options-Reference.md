# Outlook Startup Options Reference

## Summary
Provides end‑users with a reference to Outlook startup options that can be used to troubleshoot or customize how Outlook launches.

## Audience
End‑users

## Platform
Windows 11, Outlook 2025

## Last updated
2025‑12‑02

## Starting with the first screen
Customers use the **Windows Run dialog** (Win + R) to enter startup commands for Outlook.

## What customers see
- Run dialog box with a text field
- Outlook launching with special startup behavior (e.g., Safe Mode banner)
- Profile selection prompt when using profile options

## Sequence in the UI
1. Press **Win + R** to open the Run dialog
2. Type the command (e.g., `outlook.exe /safe`)
3. Press **Enter**
4. Outlook launches with the specified startup option

## Supporting concepts
- **Safe Mode (`/safe`):** Starts Outlook without add‑ins or customizations
- **Profile Selection (`/profiles`):** Prompts the user to choose a profile
- **Clean Views (`/cleanviews`):** Resets all custom views to default
- **Other switches:** Outlook supports multiple startup switches for troubleshooting

## Supporting reference
See [Install and Manage Outlook Add‑ins](Install-and-Manage-Outlook-Add-ins)

## Visuals
- Windows Run dialog: Show `outlook.exe /safe` typed in
- Outlook launching in Safe Mode: Show confirmation banner
- Run dialog with `/profiles`: Show profile selection prompt

## Related topics
- [How Outlook Stores Your Data (End‑users)](How-Outlook-Stores-Your-Data-End-users)
- [Outlook Keyboard Shortcuts Reference](Outlook-Keyboard-Shortcuts-Reference)

## Startup Options Table

| Option        | Command               | Description                                |
|---------------|-----------------------|--------------------------------------------|
| Safe Mode     | outlook.exe /safe     | Launches Outlook without add‑ins           |
| Profiles      | outlook.exe /profiles | Prompts for profile selection              |
| Clean Views   | outlook.exe /cleanviews | Resets all custom views to default        |
| No Mail       | outlook.exe /nopreview | Starts Outlook without previewing messages |