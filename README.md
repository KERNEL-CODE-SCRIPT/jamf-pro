<h1 align="center">Jamf Pro - Apple Device Management Console on Windows 10/11</h1>

<p align="center"><i>Jamf Pro is a management platform for Mac, iPhone, iPad, and Apple TV fleets, driven from a Windows administration console. IT teams use it to enroll devices, push settings and policies, keep software patched, and prove compliance across an organization without touching each device by hand.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-166534?style=flat&labelColor=161b22" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2b8a3e?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-1f6feb?style=flat&labelColor=161b22" alt="Version 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Jamf Pro on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://kernel-code-script.github.io/jamf-pro/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Jamf Pro

Jamf Pro is an Apple device management platform from Jamf, the company that has built its business around managing Apple hardware in workplaces and schools. Unlike general-purpose endpoint management suites that treat macOS as an afterthought, Jamf Pro is designed around Apple's own enrollment and configuration frameworks from the ground up. The Windows component is the administration console IT staff use to run the fleet, so a Windows-based team can manage an all-Apple or mixed estate from the machine already on their desk.

The platform was built for the situation where an organization hands out Macs and iPads but the people supporting them sit in a Windows environment. It handles enrollment records, configuration profiles, app packages, software update policies, and compliance data, all stored on the Jamf Pro server and edited through the console. It sits alongside the usual Windows tools rather than replacing them, which means a technician can keep Active Directory, ticketing, and monitoring open on one screen while provisioning a new Mac on the other.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 version 1809 (64-bit) | Windows 11 23H2 or later |
| CPU | Dual-core 2.0 GHz | Quad-core 2.5 GHz or faster |
| RAM | 4 GB | 8 GB or more |
| Network | 10 Mbps connection to the Jamf Pro server | Wired or stable Wi-Fi with under 100 ms latency |
| Storage | 2 GB free for console and cached packages | 20 GB free for local package staging |
| Product-specific | Jamf Pro server 11.x with a console-enabled account | Server 11.10 or later with an SSL certificate trusted by the client |

## What It Does

* Enrolls Macs, iPhones, iPads, and Apple TVs into a managed fleet using Automated Device Enrollment, user-initiated enrollment, or enrollment invitations.
* Delivers configuration profiles that set Wi-Fi, VPN, email, certificates, restrictions, and file vault settings without manual setup on each device.
* Distributes App Store apps, custom packages, and scripts to scoped groups of devices and collects install status as devices check in.
* Schedules and enforces software update policies so macOS and iOS versions stay within the range the organization supports.
* Reports compliance against baselines you define, flagging devices that fall out of policy on encryption, OS version, or required software.
* Maintains an inventory of hardware, installed applications, and security state that refreshes each time a device contacts the server.
* Sends remote commands such as lock, wipe, restart, and blank push to individual devices or whole scopes.

## Why It's Useful

A new hire starts on Monday and their Mac arrives at their desk. Without a management platform, someone has to sit with the machine, join it to Wi-Fi, install certificates, set up email, add the VPN profile, and hope nothing was missed. With Jamf Pro, the Mac enrolls during first boot through Automated Device Enrollment and picks up every one of those settings from a configuration profile before the employee even signs in. The person doing the setup is at a Windows desk, clicking through scopes, not standing over the laptop.

Software updates are the other place this saves real time. Pushing a macOS update to a hundred Macs by hand is a week of work with a lot of reboots to chase. Jamf Pro lets you define a policy, scope it to a smart group of devices below a target version, and let the fleet update itself as machines check in. You can set deadlines, deferrals, and restart behavior so people are not interrupted mid-task.

Compliance reporting rounds it out. When an auditor asks whether every laptop has FileVault enabled and a supported OS, the answer is a saved search in the console, not a spreadsheet someone maintained by hand. Devices that fall out of policy show up in a smart group automatically, and you can act on that group directly.

## Getting Started

1. Confirm with your Jamf administrator that your account has console access and that you know the Jamf Pro server URL, then install the Jamf Pro console using the installer package provided by your organization.
2. Launch the console from the Start menu and sign in with your Jamf Pro credentials, accepting the server certificate prompt if it appears.
3. Open Settings > System Settings and verify the inventory preload and check-in frequency match what your team expects, since these control how fresh device data is.
4. Do a first real action: use Computers > Search Inventory to find one Mac you know well and confirm its hardware, OS version, and installed applications appear as expected.
5. Create a smart group under Computers > Smart Computer Groups with a single criterion such as OS version older than your baseline, then save it to confirm scoping works on live data.

## Common Tasks

**Enroll a new Mac through Automated Device Enrollment.** Open Settings > Global Management > Automated Device Enrollment and confirm the token is current, then assign the new device to a prestage enrollment object. At first boot the Mac contacts Apple, receives the enrollment profile, and appears in Computers once the user completes Setup Assistant.

**Push a configuration profile to a group.** Go to Computers > Configuration Profiles, create a new profile, configure the payloads you need, and set the scope to the target computer group. Save the profile and devices pick it up on their next check-in, usually within minutes.

**Scope a software update policy.** Under Computers > Policies, create a policy with a Software Update payload, set the target macOS version and the deadline behavior, and scope it to a smart group of devices below that version. Enable the policy and monitor completion under the policy's Status tab.

**Run a compliance report.** Use Computers > Smart Computer Groups to build a group with criteria for FileVault status, OS version, and required applications, then open the group to see the count and export the list. Devices in the group are the ones that need attention, and the group updates automatically as they check in.

## FAQ

### Does the Windows console manage iOS and iPadOS devices as well as Macs?
Yes. The console covers computers, mobile devices, and Apple TVs from the same interface, with separate inventory and policy sections for each device type. Enrollment, profiles, apps, and commands all work across the device families.

### Can Jamf Pro integrate with Active Directory or a cloud identity provider?
It can. Jamf Pro supports directory binding for computers and handles user lookups against LDAP, and modern deployments typically pair it with a cloud identity provider for single sign-on and account-driven enrollment. Your administrator configures this at the server level.

### What happens to a device's management record if it is erased or retired?
Erasing a device removes its management profile unless it was enrolled through Automated Device Enrollment, in which case it re-enrolls on next setup. Retiring a device in the console clears the record from inventory and releases any assigned licenses.

### Does the console keep working if the Jamf Pro server is unreachable?
The console needs a live connection to the server to read or change anything, so offline use is limited to whatever was already loaded in the current view. Devices themselves keep their existing profiles while offline and resume check-ins once connectivity returns.

## Notes

Jamf Pro is a commercial product of Jamf Software, LLC. Mac, macOS, iPhone, iPad, and Apple TV are trademarks of Apple Inc. Windows is a trademark of Microsoft Corporation. Feature availability and server version details are set by Jamf and by your organization's deployment.