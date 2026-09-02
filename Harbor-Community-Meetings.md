# Harbor Community Meeting Agenda and Notes

We have one bi-weekly recurring Harbor community meeting, at [**9 PM UTC +8**](https://www.worldtimebuddy.com/?qm=1&lid=1816670,1850207,2193733,2147714,12,2643743,100,5128581,5391959&h=1816670&date=2023-1-12&sln=21-22&hf=1). We use this meeting to communicate updates to the project, listen to feedback from the Harbor community, and also collect requirements/use cases for new features. Occasionally, we may also host adhoc meetings with a specific agenda. Use the calendar link below to add the recurring meeting to your calendar.

**Meeting Link**: [https://zoom-lfx.platform.linuxfoundation.org/meeting/94638442428?password=af27773e-8389-49f3-816c-666be3335c72](https://www.google.com/url?q=https://zoom-lfx.platform.linuxfoundation.org/meeting/94638442428?password%3Daf27773e-8389-49f3-816c-666be3335c72&sa=D&source=calendar&ust=1788716434877259&usg=AOvVaw2xvnvrJzYxzX0MEVikp22_) 

**Meeting Agenda**: Read, comment, or add agenda items on the meeting notes --> https://hackmd.io/@harbor/r14BkYaOa.

**Calendar invite**: Get calendar invites to the community meetings, office hours, and other events by joining our distribution lists:

* [harbor-users](https://lists.cncf.io/g/harbor-users/topics)
* [harbor-dev](https://lists.cncf.io/g/harbor-dev/topics)

**Recordings**: [YouTube Playlist for Harbor Community Meetings](https://www.youtube.com/playlist?list=PLgInP-D86bCwTC0DYAa1pgupsQIAWPomv)

**Latest Release plans**:https://github.com/goharbor/harbor/wiki/Release-plans

This doc is meant to serve as the “one doc to rule them all” for Harbor community meetings and open discussions.
You can find slides of previous meetings on [GitHub](https://github.com/goharbor/community/tree/master/conf-calls). _Visit the [community details page](https://github.com/goharbor/community/blob/master/MEETING_SCHEDULE.md) for schedule, meeting recordings, and additional details._
If you have anything you’d like to put on the agenda, please do so below for the next meeting:


==================================================================================


# **Since 2025, the meeting agenda and notes are located on HackMD --> https://hackmd.io/@harbor/r14BkYaOa**


==================================================================================
## ARCHIVE < 2024
==================================================================================

## December 11, 2024

### Attendees
- [Vadim Bauer](https://github.com/Vad1mo) - [8gears Container Registry](https://container-registry.com/)
- Steven Ren (Broadcom)
- [Orlin Vasilev - Orlix](https://github.com/OrlinVasilev) - [SUSE](https://www.suse.com/)
- [Xavier Duthil](https://github.com/xavierduthil) - [OVHcloud](https://www.ovhcloud.com)
- [Thomas Coudert](https://github.com/thcdrt) - [OVHcloud](https://www.ovhcloud.com)

### Notes, Update, Topics
- [Florian Blampey](https://github.com/flbla) : topic : https://github.com/goharbor/harbor/issues/21251#issuecomment-2510954527
- We skip next meeting 25th December
### Discussions
- Advanced Artifact Proxying -> Docker Hub has since Nov. lower pull limits. It makes it impossible to use k8s in combination with Docker Hub.  The expectation is that users will user Harbor more for this use case. There are quite a [few issues with suggestion](https://github.com/goharbor/harbor/issues?q=is%3Aissue+is%3Aopen+label%3Aarea%2Fproxy-cache) and bugs in that space. 

## November 27, 2024
### Attendees
- Daniel Jiang (Broadcom)
- [Vadim Bauer](https://github.com/Vad1mo) - [8gears Container Registry](https://container-registry.com/)
- [Prasanth Bupd](https://github.com/bupd) - [8gears Container Registry](https://container-registry.com/)
- Steven Ren (Broadcom)
- [Sergio Méndez](https://github.com/sergioarmgpl) - [8gears Container Registry](https://container-registry.com/)
- [Mate Hajnal](https://github.com/hajnalmt) - [Red Hat](https://www.redhat.com/)
- [Xavier Duthil](https://github.com/xavierduthil) - [OVHcloud](https://www.ovhcloud.com)
- [Orlin Vasilev - Orlix](https://github.com/OrlinVasilev) - [SUSE](https://www.suse.com/)


### Notes, Update, Topics
- [Daniel] v2.11.2 Released
- [Daniel] ongoing releases v2.12.1, v2.13.0
  - https://github.com/goharbor/harbor/wiki/Release-plans
- [Prasanth] - Revamp Copy Pull Command [PR #21155]( https://github.com/goharbor/harbor/pull/21155)
- [Retagged images no longer replicating after v2.11.1 upgrade](https://github.com/goharbor/harbor/issues/20897)


### Discussions
- Orlix - Migrate Build infra to CNCF Cluster plan for January!
- [Daniel] Disable some replication adapters by default? [issue link](https://github.com/goharbor/harbor/issues/21252)
- [Daniel] Switch to hackmd for community meeting minutes: [issue link](https://github.com/goharbor/community/issues/236)
    - How should we follow up?
- [Vadim]  Upgrading the Demo Env + registry.goharbor.io - WIP - Update End of Nov.
- (Retagged images no longer replicating after v2.11.1 upgrade #20897)[https://github.com/goharbor/harbor/issues/20897)
 

## November 13, 2024
### Attendees
- Daniel Jiang (Broadcom)
- [Prasanth Bupd](https://github.com/bupd) - [8gears Container Registry](https://container-registry.com/)
- Steven Ren (Broadcom)
- [Florian Blampey](https://github.com/flbla) - [SNCF](https://www.sncf.com/)

### Notes, Update, Topics
- v2.12.0 GAed!
- ongoing releases v2.11.2, v2.13.0
  - https://github.com/goharbor/harbor/wiki/Release-plans

### Discussions

## October 30, 2024
### Attendees
- Yan Wang (Broadcom)
- [Vadim Bauer](https://github.com/Vad1mo) - [8gears Container Registry](https://container-registry.com/)
- Orlin Vasilev (SUSE)
- [Thomas Coudert](https://github.com/thcdrt) - [OVHcloud](https://www.ovhcloud.com)
- [Xavier Duthil](https://github.com/xavierduthil) - [OVHcloud](https://www.ovhcloud.com)
- [Florian Blampey](https://github.com/flbla) - [SNCF](https://www.sncf.com/)
- Ankur Kothiwal (CERN)
- [Sergio Méndez](https://github.com/sergioarmgpl) - [8gears Container Registry](https://container-registry.com/)
- Steven Ren(Broadcom)
- Chris Girard (Mirantis)
- [Prasanth Bupd](https://github.com/bupd) - [8gears Container Registry](https://container-registry.com/)

### Notes, Update, Topics
- Version 2.12.0-rc1 has been released. Please try it out and report any issues. The general availability (GA) date is November 8.

### Discussions
- KubeCon post
- Harbor CLI first [release](https://github.com/goharbor/harbor-cli/releases/tag/v0.0.1) 🎉 → https://github.com/goharbor/harbor-cli/ 
   - please add a interop matrix with the harbor core
   - let's create rc build before GA. 
   - we may enhance the tests using the CLI for harbor core as well. 
- Orlin - Migrate these meeting notes to hackmd.io
- Thomas - Latest community meeting records not available on Youtube (https://www.youtube.com/playlist?list=PLgInP-D86bCwTC0DYAa1pgupsQIAWPomv)
 - https://youtu.be/Gpul0oYeWsg
- Thomas - Harbor Operator future
- Harbor & Docker Distribution V3, How to support both options 
- [[Prasanth Bupd](https://github.com/bupd)] Issue Discussion - Refresh Button Position --> https://github.com/goharbor/harbor/issues/19754 

## October 16, 2024
### Attendees
- Yan Wang (Broadcom)
- Daniel Jiang (Broadcom)
- [Sergio Méndez](https://github.com/sergioarmgpl) - [8gears Container Registry](https://container-registry.com/)
- [Vadim Bauer](https://github.com/Vad1mo) - [8gears Container Registry](https://container-registry.com/)
- [Thomas Coudert](https://github.com/thcdrt) - [OVHcloud](https://www.ovhcloud.com)
- [Mate Hajnal](https://github.com/hajnalmt) - [Red Hat](https://www.redhat.com/)

### Notes, Update, Topics
- As we have reached the FC milestone, please plan to allocate effort for testing the candidate build.
  -  RC1 -> ~25th October
- Discussion and Ideas for Release 2.13 -> https://github.com/goharbor/harbor/discussions/21054
- Deleting the following repositories
    - https://github.com/goharbor/website-gcar-update
    - https://github.com/goharbor/cve-notification
    - https://github.com/goharbor/harbor-loongson
- [Prasanth Bupd](https://github.com/bupd) --> PRs related UI
    - https://github.com/goharbor/harbor/pull/21043 - fix overflow in vulnerability page.
    - https://github.com/goharbor/harbor/pull/21033 - fix replication scrollbar. (merged)

### Discussions
- [Daniel] What's the test status by other maintainers?
- [Daniel] Question for Vadim:  The purpose for test with Distribution v3?
- [[Prasanth Bupd](https://github.com/bupd)] Issue Discussion - Refresh Button Position --> https://github.com/goharbor/harbor/issues/19754 


## October 2, 2024
### Attendees
- [Vadim Bauer](https://github.com/Vad1mo) - [8gears Container Registry](https://container-registry.com/)
- [Thomas Coudert](https://github.com/thcdrt) - [OVHcloud](https://www.ovhcloud.com)
- [Sergio Méndez](https://github.com/sergioarmgpl) - [8gears Container Registry](https://container-registry.com/)
- [Mate Hajnal](https://github.com/hajnalmt) - [Red Hat](https://www.redhat.com/)
- [Orlin Vasilev - Orlix](https://github.com/OrlinVasilev) - [SUSE](https://www.suse.com/)


### Notes, Update, Topics
- New Demo Environment > We need to set an A-record pointing to (tbd) x.x.x.x
- Beego update on 2.11 (cherry-picking Miner Yang) https://github.com/advisories/GHSA-r6qh-j42j-pw64
- Extending Immutability Tags -> https://github.com/goharbor/harbor/issues/20989
- Netlify permission issue

### Discussions
- KubeCon NA 2024 - Meet and Lunch
- FOSDEM 2025 stand - https://fosdem.org/2025/news/2024-09-25-stands-cfp/


## September 18, 2024
### Attendees
- Daniel Jiang (Broadcom)
- [Thomas Coudert](https://github.com/thcdrt) - [OVHcloud](https://www.ovhcloud.com)
- [Sergio Méndez](https://github.com/sergioarmgpl) - [8gears Container Registry](https://container-registry.com/)
- Steven Ren (Broadcom)
- Chris Girard (Mirantis)
- Miner Yang (Broadcom)

### Notes, Update, Topics
- Trivy Adapter's repo has been forked to goharbor org:[https://github.com/goharbor/harbor-scanner-trivy](https://github.com/goharbor/harbor-scanner-trivy), issues will be opened under harbor's repo.
### Discussions
- National Holiday in China in Oct 2nd, Vadim will host for the next meeting. 
- v2.13 planning using just wiki and labels instead of project board?
- Vadim/Orlin is moving the demo.goharbor.io to AWS environment, current environment is refreshed every 2 days to a clean state. 

## September 04, 2024
### Attendees
- Yan Wang (Broadcom)
- Daniel Jiang (Broadcom)
- [Vadim Bauer](https://github.com/Vad1mo) - [8gears Container Registry](https://container-registry.com/)
- Miner Yang (Broadcom)
- Chris Girard (Mirantis)
- Steven Ren (Broadcom)
- Mate Hajnal (Red Hat)
- [Frank kung (Tencent)](https://github.com/kofj)

### Notes, Update, Topics
- Transfer the [harbor-scanner-trivy](https://github.com/aquasecurity/harbor-scanner-trivy) from aquasecurity to harbor.
  -  Lead, Daniel Jiang
- Call for review https://github.com/goharbor/community/pull/249

### Discussions
- 2.12 Release date, no GA date, feature completed gate should be reached around the end of September.
- Pending UI Review. https://github.com/goharbor/harbor/pull/20873
- Community proposal for auditlog enhancements including https://github.com/goharbor/harbor/pull/19725

## August 21, 2024
### Attendees
- Jiaolin Yang (Broadcom)
- Yan Wang (Broadcom)
- Orlin Vasilev (SUSE)
- Daniel Jiang (Broadcom)
- Chris Girard (Mirantis)
- [Vadim Bauer](https://github.com/Vad1mo) - [8gears Container Registry](https://container-registry.com/)


### Notes, Update, Topics
- Patch 2.11.1 release GAed

- No UI expert in the group. Seeking for help reviewing the UI PRs
  - https://github.com/goharbor/harbor/pull/20794
  - https://github.com/goharbor/harbor/pull/20810

### Discussions
- https://github.com/goharbor/harbor/issues/20505

## August 7, 2024
### Attendees
- Jiaolin Yang (Broadcom)
- Yan Wang (Broadcom)
- [Florian Blampey](https://github.com/flbla) - [SNCF](https://www.sncf.com/)
- Ankur Kothiwal (CERN)
- Steven Zou (Broadcom)
- Chris Girard (Mirantis)

### Notes, Update, Topics
- Status update for [v2.12](https://github.com/orgs/goharbor/projects/1#column-19954948)
  - Risks to reach the original FC date 26 Aug. Probably delay a few weeks.
    - Beijing Maintainers will attend the [KubeCon HK 2024](https://events.linuxfoundation.org/kubecon-cloudnativecon-open-source-summit-ai-dev-china/) in week of Aug 19.
    - No UI expert to work on [20811](https://github.com/goharbor/harbor/issues/20811) for planned feature [Enhance proxy-cache feature to limit the bandwidth to pull image from upstream](https://github.com/goharbor/harbor/issues/20589)

- Plan to release patch release 2.11.1 in week of Aug 19th

- Seeking for help reviewing the UI PRs
  - https://github.com/goharbor/harbor/pull/20794
  - https://github.com/goharbor/harbor/pull/20810


### Discussions
- Should we align releases of Harbor subprojects (like Terraform provider) to Harbor core releases ? How to handle new Harbor features in subprojects ?
  - Latest version of the harbor terraform provider is [v3.10.15](https://github.com/goharbor/terraform-provider-harbor/releases/tag/v3.10.15)
- Seeking for help maintaining the replication adapters
  - https://github.com/goharbor/harbor/wiki/Harbor-Replicaiton-Adapter-Owner
- Status of issue adding [client IP address in the Audit Logs](https://github.com/goharbor/harbor/pull/19725) and Audit log capability refactoring - Do we have any blockers here? Would be happy to help [Ankur]

## July 24, 2024

### Attendees
- [Thomas Coudert](https://github.com/thcdrt) - [OVHcloud](https://www.ovhcloud.com)
- [Orlin Vasilev - Orlix](https://github.com/OrlinVasilev) - [SUSE](https://www.suse.com/)
- Jiaolin Yang (Broadcom)
- [Florian Blampey](https://github.com/flbla) - [SNCF](https://www.sncf.com/)
- [Jim](https://github.com/njucjc) - [Alibaba Cloud]
- Robert Illing - Mirantis
- Slava Lysunkin - Mirantis
- Brad Fewster - Mirantis
- Chris Girard - Mirantis

### Notes, Update, Topics
- Jim - Replication support acr ee (https://github.com/goharbor/harbor/pull/19658)

### Discussions
- new people intros/Mirantis
- KubeCon NA SLC - Project update ideas

## July 10, 2024

### Attendees
- [Thomas Coudert](https://github.com/thcdrt) - [OVHcloud](https://www.ovhcloud.com)
- [Florian Blampey](https://github.com/flbla) - [SNCF](https://www.sncf.com/)
- Jiaolin Yang (Broadcom)
- [Vadim Bauer](https://github.com/Vad1mo) - [8gears Container Registry](https://container-registry.com/)
- [Carlos Vega](https://github.com/cvegagimenez) - [Dynatrace](https://www.dynatrace.com) 
- [Prasanth Bupd](https://github.com/bupd)

### Notes, Update, Topics
- Harbor Satellite, Presentation of results LFX mentorship program by Roald Brunell. 

### Discussions
- 


## June 26, 2024

### Attendees
- [Orlin Vasilev - Orlix](https://github.com/OrlinVasilev) - [SUSE](https://www.suse.com/)
- [Thomas Coudert](https://github.com/thcdrt) - [OVHcloud](https://www.ovhcloud.com)
- [Florian Blampey](https://github.com/flbla) - [SNCF](https://www.sncf.com/)
- Jiaolin Yang (Broadcom)
- [Vadim Bauer](https://github.com/Vad1mo) - [8gears Container Registry](https://container-registry.com/)
- [Joan Miquel Luque](https://github.com/xoanmi) - [Dynatrace](https://www.dynatrace.com)
- [Carlos Vega](https://github.com/cvegagimenez) - [Dynatrace](https://www.dynatrace.com) 

### Notes, Update, Topics
- Planning 2.12.0 
  - start to label the issues for 2.12.0. Plan to get the list finalized around July 12th.


### Discussions


## June 12, 2024

### Attendees
- [Orlin Vasilev - Orlix](https://github.com/OrlinVasilev) - [SUSE](https://www.suse.com/)
- [Thomas Coudert](https://github.com/thcdrt) - [OVHcloud](https://www.ovhcloud.com)
- [Florian Blampey](https://github.com/flbla) - [SNCF](https://www.sncf.com/)
- Jiaolin Yang (Broadcom)
- [Vadim Bauer](https://github.com/Vad1mo) - [8gears Container Registry](https://container-registry.com/)

### Notes, Update, Topics
- [KubeCon China 2024 HongKong](https://events.linuxfoundation.org/kubecon-cloudnativecon-open-source-summit-ai-dev-china/) 
  - Harbor has maintainer track session and one CFP accepted.


### Discussions
 - Orlix - adopt Pulumi provider for Harbor and nominate Engin as maintainer - https://lists.cncf.io/g/cncf-harbor-maintainers/topic/pulumi_provider_for_harbor/106519285
- 2.9.4 and 2.10.3 Release with fixes. 
- Multiple Visibility Levels and enforcement Levels for Projects [#242](https://github.com/goharbor/community/pull/242)
 


## May 29, 2024

### Attendees
- [Orlin Vasilev](https://github.com/OrlinVasilev) - [SUSE](https://www.suse.com/)
- Jiaolin Yang - Broadcom
- [Maxime Gagliardini](https://github.com/gaglimax) - [SNCF](https://www.sncf.com/)
- [Thomas Coudert](https://github.com/thcdrt) - [OVHcloud](https://www.ovhcloud.com)
- [Prasanth Bupd](https://github.com/bupd)
- [Bishal Das](https://github.com/bishal7679)
- [Vadim Bauer](https://github.com/Vad1mo) - [8gears Container Registry](https://container-registry.com/)

### Notes, Update, Topics
- Jiaolin 
  - The v2.11 RC1 out on May 17th. Preparing the RC2
  - We are asking the community to run some testing of features and workflows.
- KubeCon Hong Kong, (Harbor will be present with maintainers track, and lighting talk 
- @Vadim, updates from LFX mentorship program, 
- kubelet image credential provider


### Discussions
- [Robot account possible permissions are too limited #20076
](https://github.com/goharbor/harbor/issues/20076)

## May 15, 2024

### Attendees
- [Orlin Vasilev](https://github.com/OrlinVasilev) - [SUSE](https://www.suse.com/)
- [Jiaolin Yang] - Broadcom
- [Florian Blampey](https://github.com/flbla) - [SNCF](https://www.sncf.com/)
- [Prasanth Bupd](https://github.com/bupd)
- [Thomas Coudert](https://github.com/thcdrt) - [OVHcloud](https://www.ovhcloud.com)

### Notes, Update, Topics

### Discussions
- Orlix 
  - KubeCon China CfP and benefits
  - KubeCon NA CfP and benefits
  - Rancher Live Harbor Vadim and Yan?
- Jiaolin 
  - The v2.11 RC1 will be out soon. Maybe by this week.
    - Inform Orlix when release to notify the community!


## Apr 17, 2024

### Attendees
- [Vadim Bauer](https://github.com/Vad1mo) - [8gears Container Registry](https://container-registry.com/)
- [Jiaolin Yang] - Broadcom
- [Orlin Vasilev](https://github.com/OrlinVasilev) - [SUSE](https://www.suse.com/)
- [Thomas Coudert](https://github.com/thcdrt) - [OVHcloud](https://www.ovhcloud.com)
- [Rodolfo Sanchez](https://github.com/dolfolife)
- [Florian Blampey](https://github.com/flbla) - SNCF

### Notes, Update, Topics
- Jiaolin - Release Updates 2.11, GA will be second half of May. https://github.com/orgs/goharbor/projects/1
- @Vadim - Analytics to the goharbor.io website, [PR544](https://github.com/goharbor/website/pull/544)
- @Rodolfo Onboarding and Building from source
- @Vadim, Updates from LFX mentorship program
- @Vadim, Harbor CLI
- @Vadim, Harbor Satellite
- Jiaolin - China Labour Day Holiday (May 1 - May 5). Beijing team will be offline during that time.
- Jiaolin - KubeCon China 2024 (Hongkong) - https://events.linuxfoundation.org/kubecon-cloudnativecon-open-source-summit-ai-dev-china/
  - CFP Closes: Sunday, May 5 at 11:59 pm China Standard Time (UTC +8)
- Orlix - May 1 we cancel the community meeting

## Apr 03, 2024

### Attendees
- [Vadim Bauer](https://github.com/Vad1mo) - [8gears Container Registry](https://container-registry.com/)
- [Jiaolin Yang] - Broadcom
- [Orlin Vasilev](https://github.com/OrlinVasilev) - Still happily unemployed! :)
- [Thomas Coudert](https://github.com/thcdrt) - [OVHcloud](https://www.ovhcloud.com)


### Notes, Update, Topics
- Jiaolin - 2.11 status update
  - as there were two maintainers to attend KubeCon which cause to delay the release about 1 week. FC Date: move from 08 Apr to 15 Apr.
- Shengwen - registry.goharbor.io credentials. 
- Orlin - KubeCon, no update :D
- Damian Leon - Vergin Media O2 UK - login logs! - to open issue
## Mar 20, 2024
Community call skipped-
Meet us at the KubeCon in Paris.

## Mar 06, 2024
### Attendees
- [Vadim Bauer](https://github.com/Vad1mo) - [8gears Container Registry](https://container-registry.com/)
- [Jiaolin Yang] - Broadcom
- [Thomas Coudert](https://github.com/thcdrt) - [OVHcloud](https://www.ovhcloud.com)

### Notes
- Jiaolin - 2.11 status update
  - Working on the SBOM feature, Support the Distribution spec v1.1.
  - delayed about 3 weeks. Target FC Date: move from 18 Mar to 08 Apr
  - [PRs](https://github.com/goharbor/harbor/pulls?q=is%3Apr+SBOM)
- Updates from the LFX
  - Harbor CLI (Quick Roadmap, initial release, Aman onboarded)
  - Harbor Satellite (Kick-off meeting watch recording, Slack Group, ) 
- discussion on `registry.goharbor.io` 
- Issue Discussion
  - [#20088](https://github.com/goharbor/harbor/issues/20088) (Notes, ) 
  - https://github.com/goharbor/harbor/issues/20076.
  - PR Add option to store IP-Addresses and/or user-agents details in audit logs [#19725](https://github.com/goharbor/harbor/pull/19725)
  - Feature export Harbor statistics as Prometheus metric [#18679](https://github.com/goharbor/harbor/pull/18679) 
 

## Feb 21, 2024
### Attendees
- [Vadim Bauer](https://github.com/Vad1mo) - [8gears Container Registry](https://container-registry.com/)
- [Florian Blampey](https://github.com/flbla) - SNCF
- [Thomas Coudert](https://github.com/thcdrt) - [OVHcloud](https://www.ovhcloud.com)
- [Jiaolin Yang] - Broadcom

### Notes
- Scarf.sh, How it can help to visualize and analyze how harbor is used. Related [PR#19725 ](https://github.com/goharbor/harbor/pull/19725) 
- https://join.slack.com/t/scarf-community/shared_invite/zt-2c5nghmlj-f6vRqHyh1Y0NXJAdg~mN0w
- Terraform Documentation
- Harbor Operator --> Community outreach @Orlin
- LFX Mentorship Update candidate selection.
- 2.11 > probably delay > [PR Discussion](https://github.com/goharbor/community/blob/db340bf9b6d56fb94c9fb6484a4d04e4540fe497/proposals/new/sbom_gen_scan.md)

## Feb 07, 2024
### Attendees
- [Vadim Bauer](https://github.com/Vad1mo) - [8gears Container Registry](https://container-registry.com/)
- [Florian Blampey](https://github.com/flbla) - SNCF
- [Orlin Vasilev](https://github.com/OrlinVasilev) - none :) 
- [Thomas Coudert](https://github.com/thcdrt) - [OVHcloud](https://www.ovhcloud.com)
- [Aman](https://github.com/amands98) - Open Source Developer :)

### Updates
- Harbor LFX Mentorship program
- https://mentorship.lfx.linuxfoundation.org/project/8654848d-1233-4e9f-8ed6-559af0ea8298
- https://mentorship.lfx.linuxfoundation.org/project/31d2e818-5ce1-4f87-aba1-a8b2f71a0e01
- Orlin 
  - Not a VMware employee anymore but stays as Community Lead
  - Maintainers track
  - KubeCon Keynote Update Video uploaded
- LFX Insights v3 for Harbor --> (Orlin will request activation)
- Switching from base images to scratch, (distroless or wolfi if scratch is not supported). A proposal(tbd)
- Issue about Redis cache => https://github.com/goharbor/harbor/issues/19695 (Thomas Coudert)
- [Revamping the harbor-cli](https://github.com/goharbor/harbor-cli/pull/4)(@amands98)


## Jan 24, 2024
### Attendees
- [Jiaolin Yang] - VMware/Broadcom 
- [Vadim Bauer](https://github.com/Vad1mo) - [8gears Container Registry](https://container-registry.com/)
- [Thomas Coudert](https://github.com/thcdrt) - [OVHcloud](https://www.ovhcloud.com)

### Updates
- Security Mailing List Request
- Open PRs (Website, Harbor Core, Harbor Helm), review and accept the easy ones)
- Community Proposals 2.11 (Currently one)
- Harbor Operator (still 2.4 release)
  - Not many ongoing operations
  - Suggestion (Communicate with people on mailing list, Slack, and discussion to ask for contributions) @orlin
- User Harbor ourselves [#237](https://github.com/goharbor/community/pull/237/files) @vad1mo
- Maintainer track accepted for KubeCon (Preparation)
- Second presentation accepted: Leveraging OCI 1.1 for Enhanced SBOM Integration and Vulnerability Scanning in Harbor


## Jan 10, 2024
### Attendees
- [Orlin Vasilev](https://github.com/OrlinVasilev) - VMware/Broadcom 
- [Jiaolin Yang] - VMware/Broadcom 
- [Vadim Bauer](https://github.com/Vad1mo) - [8gears Container Registry](https://container-registry.com/)
- [Thomas Coudert](https://github.com/thcdrt) - [OVHcloud](https://www.ovhcloud.com)

### Updates
- Jiaolin - 2.11 plan proposal
  - Community proposals --> https://github.com/goharbor/harbor/discussions/19791
  - focus on SBOM - https://github.com/goharbor/harbor/issues/19130
  - Proposed Milestones:
    - Feature Freeze: 22 Jan 2024
    - Target FC: 18 Mar 2024
    - Target RC1: 01 Apr 2024
    - Target RC2: 08 Apr 2024
    - Target GA: 15 Apr 2024
  - 2.11 candidate list - https://github.com/goharbor/harbor/labels/candidate%2F2.11.0

### Discussion Topics 
- Vadim - Feature proposal. First class support for other OCI artifacts based on [this discussion](https://github.com/goharbor/harbor/discussions/18396#discussioncomment-5600339).
- Orlin - Product Owner/Project Manager roles in the community - we don't have acting PM/PO for the last 2 years...
- Orlin - Migrate these meeting notes to hackmd.io
- Lukas - Automating go-client releasing https://github.com/goharbor/go-client/pull/22
- Vadim - Fixes and new features in [Chartmuseum2OCI](https://github.com/goharbor/chartmuseum-migration-tools/tree/main/chartmuseum2oci)
- Vadim - LFX Mentorship program - https://docs.google.com/document/d/1cIu0I9QfMpb1Sbca1X7b4paKiJPw3imgm73yNxoR2sc/edit#heading=h.nskv58mbgc4o


## Dec 13, 2023
### Attendees
- [Vadim Bauer](https://github.com/Vad1mo) - [8gears Container Registry](https://container-registry.com/)
- [Florian Blampey](https://github.com/flbla) - SNCF
- Jiaolin Yang
- [Orlin Vasilev](https://github.com/OrlinVasilev) - VMware/Broadcom 
### Updates
- Jiaolin Yang - release 2.10 status updates
  - ask for review on the doc PR for 2.10 feature: https://github.com/goharbor/website/pull/517
### Discussion Topics 
 - Automating go-client releasing https://github.com/goharbor/go-client/pull/22
 - Harbor on ARM, what we should have 
 - Make Harbor Contributor friendly
    - devpod
    - gitpod
    - uffizzi
    - [DevContainers](https://containers.dev/)
- Vadim/Orlin - Drink your own Champange(dog food) - AWS limits

## Nov 29, 2023
### Attendees
- Jiaolin Yang - [VMware](https://github.com/vmware-tanzu)
- [Vadim Bauer](https://github.com/Vad1mo) - [8gears Container Registry](https://container-registry.com/)
- [Thomas Coudert](https://github.com/thcdrt) - [OVHcloud](https://www.ovhcloud.com)
- Shrikanth ND - Mercedes-Benz AG Group
- [Dexter Horthy](https://github.com/dexhorthy) - [Replicated](https://www.replicated.com)
- [Florian Blampey](https://github.com/flbla) - SNCF

### Updates
- Jiaolin Yang - release 2.10 status updates
  - RC will arrive next week (#49)
  - Request to community to test 2.10
  - Release is on track for December


### Discussion Topics 
- Recap Harbor @KubeCon
  - Harbor talks https://www.youtube.com/watch?v=1QWy2zO0gBY&list=PLj6h78yzYM2MYc0X1465RzF_7Cqf7bnqL&index=200
- Harbor on ARM, current state and adoption. – Vadim 
- Access to Replicated's Compatibility Matrix - Dex
- [Add system quota](https://github.com/goharbor/community/pull/226) - Thomas

## Nov 15, 2023
### Attendees
- Jiaolin Yang - [VMware](https://github.com/vmware-tanzu)
- [Thomas Coudert](https://github.com/thcdrt) - [OVHcloud](https://www.ovhcloud.com)

### Updates
- Jiaolin Yang - release 2.10 status update

### Discussion Topics 

## Nov 01, 2023
### Attendees
- Jiaolin Yang - [VMware](https://github.com/vmware-tanzu) 
- [Vadim Bauer](https://github.com/Vad1mo) - [8gears Container Registry](https://container-registry.com/)
- [Thomas Coudert](https://github.com/thcdrt) - [OVHcloud](https://www.ovhcloud.com)

### Updates
- Jiaolin Yang - [Harbor at Windy KubeCon + CloudNativeCon North America 2023 - Chicago](https://goharbor.io/blog/harbor-at-kubecon-chicago-2023/)
- Shijun Sun - Proposal: [Expose robot-full-permission on the Harbor UI](https://github.com/goharbor/community/pull/232)

### Discussion Topics 

## Oct 18, 2023
### Attendees
- [Orlin Vasilev](https://github.com/OrlinVasilev) - [VMware](https://github.com/vmware-tanzu)
- [Thomas Coudert](https://github.com/thcdrt) - [OVHcloud](https://www.ovhcloud.com)
- [Florian Blampey](https://github.com/flbla) - SNCF

### Updates
- Yan Wang - KubeCon Shanghai update !!

### Discussion Topics
 - [Idea, of adding automatic image patching to Harbor using https://github.com/project-copacetic/copacetic](https://github.com/goharbor/community/pull/233/files)
 - Orlin/Josh/Vibhav - Uffizzi:
   - actual PR for CI https://github.com/goharbor/harbor/pull/19415; 
   - docs https://github.com/goharbor/website/pull/501
   - demo https://github.com/waveywaves/harbor/ 

## Oct 4, 2023
### Attendees
- [Orlin Vasilev](https://github.com/OrlinVasilev) - [VMware](https://github.com/vmware-tanzu)
- [Thomas Coudert](https://github.com/thcdrt) - [OVHcloud](https://www.ovhcloud.com)
- [Vadim Bauer](https://github.com/Vad1mo) - [8gears Container Registry](https://container-registry.com/)
- Josh/Vibhav - Ufizzi
- Ahmed/Jerome/Hamdi 

### Updates
 will be the Mid-Autumn Festival and National Day holidays. Beijing team will be off during that week.

### Discussion Topics
 - Idea, of adding automatic image patching to Harbor using https://github.com/project-copacetic/copacetic
 - Josh/Vibhav - https://github.com/goharbor/harbor/pull/19415  ; https://github.com/waveywaves/harbor/ 
 - Hamdi/Ahmed/Jerome - https://github.com/goharbor/harbor/issues/19385


## Sep 20, 2023
### Attendees
- [Orlin Vasilev](https://github.com/OrlinVasilev) - [VMware](https://github.com/vmware-tanzu)
- [Thomas Coudert](https://github.com/thcdrt) - [OVHcloud](https://www.ovhcloud.com)
- [Jiaolin Yang] - VMware

### Updates
- Orlin - PR for Blog post KubeCon Shanghai - https://github.com/goharbor/website/pull/497
- Jiaolin - Sep 29th to Oct 6th will be the Mid-Autumn Festival and National Day holidays. Beijing team will be off during that week.

### Discussion Topics

## Sep 6, 2023
### Attendees
- [Yan Wang](https://github.com/wy65701436) - VMware
- [Jiaolin Yang] - VMware
- [Vadim Bauer](https://github.com/Vad1mo) - [8gears Container Registry](https://container-registry.com/)
- [Florian Blampey](https://github.com/flbla) - SNCF
- [Thomas Coudert](https://github.com/thcdrt) - [OVHcloud](https://www.ovhcloud.com)

### Updates
- Rolled back the problematic v2.9.0 binaries and published an new one. The digest of problematic goharbor/harbor-portal:v2.9.0 is sha256:ff216a14f71c38b9e5210b81e0cdd40eca88dda447f9eaecac05403260c73378, if you prefer not to replace all images, it is crucial to at least replace the goharbor/harbor-portal:v2.9.0 image.

### Discussion Topics

- Yuchen Zhu - Demo of replication between harbor and volcengine registry

## August 23, 2023
### Attendees
- [Yan Wang](https://github.com/wy65701436) - VMWare
- [Thomas Coudert](https://github.com/thcdrt) - [OVHcloud](https://www.ovhcloud.com)
- [Jiaolin Yang] - VMWare
- [Vadim Bauer](https://github.com/Vad1mo) - [8gears Container Registry](https://container-registry.com/)

### Updates
- Yan - 2.9 Release postponed for August 31st due to the RC2 is beeing blocked by the critical CVEs that require fixes from the Photon team.

### Discussion Topics
* Discuss 2.10 plan
   - Initial timeline: 28 Aug 2023 -> 18 Dec 2023
   - Proposed Milestones:  
     * Feature Freeze: 25 Sep 2023  
     * Target FC: 20 Nov 2023  
     * Target RC1: 04 Dec 2023  
     * Target RC2: 11 Dec 2023  
     * Target GA: 18 Dec 2023  
   - Major items proposed:
     * SBom Integration
     * Advanced Robot access UI access
     * Distribution Spec v1.1 phase 3
   - The initial 2.10 list [here](https://github.com/goharbor/harbor/issues?q=is%3Aissue+label%3Atarget%2F2.10.0)
   - The 2.10 candidate list [here](https://github.com/goharbor/harbor/issues?q=is%3Aopen+is%3Aissue+label%3Acandidate%2F2.10.0+)

## August 9, 2023
### Attendees
- [Yan Wang](https://github.com/wy65701436) - VMWare
- Shrikanth ND Mercedes-Benz R&D India
### Updates
- Yan - Community 2.9 release update, we are now in [RC1](https://github.com/goharbor/harbor/releases/tag/v2.9.0-rc1).
- Yan - KubeCon Shanghai 2023
  - Kiosk - PM shifts
  - Maintainers track
  - Lighting talk
  - Project Update - Keynote session

### Discussion Topics
- NA

## July 26, 2023
### Attendees
- [Orlin Vasilev](https://github.com/OrlinVasilev) - [VMware](https://github.com/vmware-tanzu)
- [Thomas Coudert](https://github.com/thcdrt) - [OVHcloud](https://www.ovhcloud.com)
- [Florian Blampey](https://github.com/flbla) - SNCF
- Jiaolin Yang - VMware
- [Yan Wang](https://github.com/wy65701436) - VMWare

### Updates
- Orlin - If your talk is accepted in KubeCon China/NA Please drop me a line so I can write up a blog for China first and then Chicago

### Discussion Topics
- Orlin - looking for someone to replace me on 9th, 23rd - August and 6th of September to lead community meetings!
- Orlin - Any other sub-project who needs resources in CNCF Cluster for testing and builds drop me a line to figure this out
- Orlin - Add label: target/X.X.X in the community repository for proposals as well so we can keep track!
- Orlin - LFX Mentorship program - LET'S COMPLETE THIS :) - https://github.com/goharbor/community/pulls?q=is%3Apr+is%3Aopen+label%3ALFX-
- Yan/Jiaolin - 2.9 Release postponed for August 21st
- Yan/Thomas - operator release 1.4(for v2.6) released with v2.9

Mentorship
## July 12, 2023
### Attendees
- Orlin Vasilev (VMware)
- [Thomas Coudert](https://github.com/thcdrt) - [OVHcloud](https://www.ovhcloud.com)
- [Vadim Bauer](https://github.com/Vad1mo) - [8gears Container Registry](https://container-registry.com/)
### Updates
- Orlin - KubeCon China is all set
- Orlin - CNCF Cluster AWS Account for Harbor available
### Discussion Topics
- Daojun - Introduce the security Hub feature: https://github.com/stonezdj/community/blob/add_cve_search/proposals/new/securityhub.md
- Orlin - KubeCon NA 2023 - Kiosk, Project meeting, Maintainers track, Project Update!
- Orlin - Zapier account under cncf-harbor-maintainers@lists.cncf.io - Zoom to Youtube 
- Yan Wang - Community 2.9 release update
- Orlin - https://github.com/goharbor/harbor/pull/18767 - CNCF is ok with the change!

## June 28, 2023

### Attendees
* Orlin Vasilev - VMware
* [David van der Spek](https://github.com/DavidSpek) - [Plural](https://www.plural.sh/)
* Andrea Frittoli - IBM
* Stefan Stieber - DHL
* [Vadim Bauer](https://github.com/Vad1mo) - [8gears Container Registry](https://container-registry.com/)
* [Thomas Coudert](https://github.com/thcdrt) - [OVHcloud](https://www.ovhcloud.com)
* Jiaolin Yang - VMware
* [Wilfed Almeida](https://github.com/WilfredAlmeida) - Former LFX Mentee

### Updates

### Discussion Topics
 - Orlin 
    - KubeCon Project Update - August 10th, - topics please release 2.9
    - Maintainers tracks for KubeCon China and NA
    - Kiosks for KubeCon China and NA
 - David
    - Demo of PR #18686 to fix IRSA on AWS
 - Andrea
    - Demo of [PR #18853](https://github.com/goharbor/harbor/pull/18853) for [CDEvents adoption proposal](https://github.com/goharbor/community/pull/229/files?short_path=aebf0e9#diff-aebf0e9e161795102162cb6c29da408fdc5f5933adff378b2362e569b08a91d6)
 - Stefan
    - Proposal for migration guide Helm -> OCI ([Link](https://github.com/goharbor/harbor/wiki/Migrate-helm-chart-to-oci-registry-in-Harbor))
    - Gist for script, that reads all charts from a project and then pushes it as an OCI artifact to the registry [Link to GIST](https://gist.github.com/srvsstieber/96443b8d022af2ac8582baa948fb614b)
  - Vadim – Lets fix the GC, sorting open GC issues, etc. open PRs: [18855](https://github.com/goharbor/harbor/pull/18855), [18861](https://github.com/goharbor/harbor/pull/18861), [18576](https://github.com/goharbor/harbor/pull/18576), [16516](https://github.com/goharbor/harbor/pull/16516) [Open GC Issues](https://github.com/goharbor/harbor/issues?q=is%3Aissue+is%3Aopen+GC), suggested solution https://github.com/goharbor/harbor/issues/12948#issuecomment-1545296951

  - Thomas - Doc about Notary -> cosign "migration"
  - Wilfred - Talk about ephemeral VMs for PRs powered by [UffizziCloud](https://github.com/UffizziCloud/uffizzi)

## June 14, 2023

### Attendees
* Orlin Vasilev - VMware
* [Vadim Bauer](https://github.com/Vad1mo) - [8gears Container Registry](https://container-registry.com/)
* [Andrea Frittoli](https://github.com/afrittoli/) - IBM, [CDEvents](https://cdevents.dev), [CDF](https://cd.foundation)
* Stefan Stieber - DP DHL
* Yan Wang - VMWare
* [Thomas Coudert](https://github.com/thcdrt) - [OVHcloud](https://www.ovhcloud.com)
* Jiaolin Yang - VMware
* [Florian Blampey](https://github.com/flbla) - SNCF
* Lukas Hauser - [TNG Tech](https://www.tngtech.com/)

### Updates
- Thomas - Harbor Operator - update community meeting - recording - https://www.youtube.com/watch?v=dZBNPIv6fug
Invite : https://lists.cncf.io/g/harbor-users/message/308?p=%2C%2C%2C20%2C0%2C0%2C0%3A%3Arecentpostdate%2Fsticky%2C%2Coperator%2C20%2C2%2C0%2C97796892


### Discussion Topics
- Feat(Logging): create new JSON logger - https://github.com/goharbor/harbor/pull/18142 
- ([Andrea](https://github.com/afrittoli/)) - [CDEvents](https://cdevents.dev) Proposal: [issue](https://github.com/goharbor/community/issues/225), [draft](https://hackmd.io/fNI4B111Sq6HESk7a5KVNA)
      - Orlin - to provide links in new proposal for event implementation
- Cyberwatch - demo! - Florian Wininger
- [Update of the go client](https://github.com/goharbor/go-client/pull/16) - Lukas Hauser
- Go-client, and return values - Vadim on behalf of Akshat Akshat
- [Help With REDIS](https://github.com/goharbor/harbor/issues/18200) - Stefan Stieber

## May 31, 2023

### Attendees
* Orlin Vasilev - VMware
* [Vadim Bauer](https://github.com/Vad1mo) - [8gears Container Registry](https://container-registry.com/)
* [Thomas Coudert](https://github.com/thcdrt) - [OVHcloud](https://www.ovhcloud.com)

### Updates
- Thomas - Harbor Operator - update community meeting - recording - https://www.youtube.com/watch?v=dZBNPIv6fug
Invite : https://lists.cncf.io/g/harbor-users/message/308?p=%2C%2C%2C20%2C0%2C0%2C0%3A%3Arecentpostdate%2Fsticky%2C%2Coperator%2C20%2C2%2C0%2C97796892

### Discussion Topics
- Orlin - KubeCon - CfPs?
  - Yan - KubeCon CfP with MS about Notary v2 signatures
- Florian - Harbor terraform provider release 3.9 and 3.9.1 annoncement and contact Pulumi for update
- Yan - FOSSA scanner not working
- Orlin - survey to send a shared document with the questions
- Orlin - for next meeting - the summer vac and release date
- Orlin - for next meeting - community meeting note taking tool
- Orlin - malware scanner mail chain 
- Yan/Orlin - blog about notary deprecation and use of cosign signatures
- Thomas - ChartMuseum migration to OCI - https://github.com/goharbor/harbor/wiki/Migrate-helm-chart-to-oci-registry-in-Harbor and https://github.com/container-registry/helm-charts-oci-proxy
## May 17, 2023

### Attendees
* Jiaolin Yang - VMware
* [Vadim Bauer](https://github.com/Vad1mo) - [8gears Container Registry](https://container-registry.com/)

### Discussion Topics
- Jiaolin - 2.9 reached to the Feature Freeze date (May 15th)
   - Here is the [project board](https://github.com/orgs/goharbor/projects/1)
   - The complete 2.9 list [here](https://github.com/goharbor/harbor/issues?q=is%3Aissue+label%3Atarget%2F2.9.0)
- Vadim - Into to **Helm Chart OCI Proxy**
   - Transparently proxy and transform [Chart Repository styled](https://helm.sh/docs/topics/chart_repository/) Helm Charts as OCI artifacts. Now you can address any public Chart Repository styled Helm Chart as an OCI image.
   - https://github.com/container-registry/helm-charts-oci-proxy 
   - Suggest Vadim to create a blog for this.
- Vadim - When we remove Notary, we should bump the version of Harbor to 3.0


## May 3, 2023

### Attendees
* Orlin Vasilev - VMware

### Discussion Topics
- Orlin - KubeCon China/Chicago - CfP Open
- Stefan - OCI Helm Charts - Vadim's project for Helm Chart Migration
- Stefan - to join the terraform provider effort!
- Wilfred - Review the proposal for versatile replication filters [proposal 221](https://github.com/goharbor/community/pull/221)
- Onno Brouwer - 
https://github.com/goharbor/harbor/issues/13242
https://github.com/goharbor/harbor/issues/13231
- Vadim - OCI helm charts proxy - https://github.com/container-registry/helm-charts-oci-proxy
## April 19, 2023

### Attendees
* Jiaolin Yang - VMware

### Discussion Topics
* Discuss 2.9 plan
   - Initial timeline: 18 April 2023 -> 14 Aug 2023
   - Proposed Milestones:  
     * Feature Freeze: 15 May 2023  
     * Target FC: 17 July 2023  
     * Target RC1: 31 July 2023  
     * Target RC2: 07 Aug 2023  
     * Target GA: 14 Aug 2023  
   - Major items proposed:
     * Adopt OCI spec v1.1.0 phase 2
     * CVE Database
     * Performance improvement
     * GC enhancement
     * Remove Notary v1
   - The initial 2.9 list [here](https://github.com/goharbor/harbor/issues?q=is%3Aissue+label%3Atarget%2F2.9.0)
   - The 2.9 candidate list [here](https://github.com/goharbor/harbor/issues?q=is%3Aopen+is%3Aissue+label%3Acandidate%2F2.9.0+)


## April 5, 2023

### Attendees
* [Orlin Vasilev](https://github.com/OrlinVasilev) - Orlix - VMware

### Discussion Topics
 - Orlix - Update Proposal process - https://github.com/goharbor/harbor/pull/18379
 - Orlix - PR older than 10 months - https://github.com/goharbor/harbor/pull/16969
 - Orlix - KubeCon who is joining?

### Updates
 - Orlix - China maintainers and contributors are on holiday today!


## March 22, 2023

### Attendees
* Chenyu Zhang - VMware
* [Orlin Vasilev](https://github.com/OrlinVasilev) - Orlix - VMware
* Jiaolin Yang - VMware
* [Vadim Bauer](https://github.com/Vad1mo) - [8gears Container Registry](https://container-registry.com/)

### Discussion Topics
- [Chenyu] Demo webhook enhancement and CloudEvents integration
- Orlix
  - Add Anmol as PM - https://github.com/goharbor/community/pull/219
  - Update the process for proposals - https://github.com/goharbor/harbor/pull/18379
### Updates
- Orlix - KubeCon Project Update 45 sec video:
  - 2.7 and 2.8 release
  - OCI 1.1.0 Spec
  - Cloud Events
  - Deprecations in 2.8 - ChartMuseum(removed) and Notary(cosign) - deprecated(but still there announced since 2.6)
  - LFX Mentorship program
  - Hope I can fit that in 45 sec :)
- Orlix - 2.8 release date? On KubeCon ? :) April 17th!
- Orlix - LFX Mentorship program dev resources - Equinix only bare metal machines - need another approach - AWS, Linode ... [codespaces](https://github.com/features/codespaces), [GitPod for open source projects](https://www.gitpod.io/for/opensource)
- Orlix - Harbor at KubeCon 
  - Project meeting on April 18th 1pm Auditorium Center | G111
- 8gears, is working on a proxy that will allow to fetch HelmCharts as OCI images.

## March 08, 2023

### Attendees
* @OrlinVasilev - VMware
* Jiaolin Yang - VMware
* Yan Wang - VMware
* [Vadim Bauer](https://github.com/Vad1mo) - [8gears Container Registry](https://container-registry.com/)

### Discussion Topics

- [Jiaolin] 2.8 FC and RC1 postpone at least 1 week
  - FC: March 13th -> March 20th
  - RC1: March 27th -> April 3rd
- [Jiaolin] Call for French speakers to help in reviewing PR [Improve Portal french translation](https://github.com/goharbor/harbor/pull/18289)
- [Yan Wang] Proposal of distribution v1.1 adoption https://github.com/goharbor/community/pull/217


### Updates
- Orlin - KubeCon Europe 2023
  - Kiosk - PM shifts
  - in person Project meeting 18th April 1pm
  - Maintainers track
  - Project Update - Keynote session - ideas please! :)
  - Drinks?
- Orlin - LFX Mentorship program

## February 22, 2023

### Attendees
* @OrlinVasilev - VMware
* @MarcelMue - Giant Swarm
* @PaarthAgarwal
* @[Nageshbansal](https://github.com/Nageshbansal)
* Jiaolin Yang - VMware
* [Simon Zhao](https://github.com/4everming) - VMware

### Discussion Topics

[Chenyu] Proposal - [Support Cloud Event For Webhook](https://github.com/goharbor/community/pull/213)   
[Simon]  Tech talk - [Brief introduction for Project Narrows](https://github.com/vmware-tanzu/cloud-native-security-inspector)
[Marcel] Harbor-operator - CRD size too large for helm release
[Orlin] Uffizzi - https://github.com/goharbor/harbor/pull/18127 - give it a try on backstage https://pr-16486-deployment-16869-backstage.app.uffizzi.com/

### Updates
- Orlin - Welcome Anmol Kaul - new PM from VMware side!


## February 8, 2023

### Attendees
* @OrlinVasilev - VMware
* @slushysnowman - NS
* [Vadim Bauer](https://github.com/Vad1mo) - [8gears Container Registry](https://container-registry.com/)
* Jiaolin Yang - VMware

### Updates


### Discussion Topics
- Orlix - https://github.com/goharbor/community/pull/124 - System Wide Enable / disable anonymous access
- Orlix/Vadim/Yan - https://github.com/cncf/mentoring/tree/main/lfx-mentorship/2023/01-Mar-May#harbor
- Orlix - Roger no longer with our team :(
- Orlix - KubeCon
  - Maintainers talk accepted
  - All other talks rejected
  - we will have kiosk and project meeting
- slushysnowman - https://github.com/goharbor/community/pull/212 - Modify how scan all functionality works
  - Yan Wang to share some info about DB optimisation
- @lengrongfu - https://github.com/goharbor/harbor/pull/17392 - eat: Optimize quota checking when pushing images
- Orlix - Book - https://link.springer.com/book/10.1007/978-981-19-2727-0
- Orlix - https://github.com/goharbor/harbor/pull/18127
- Jiaolin - 2.8 reached the planned milestone Feature Freeze: 06 Feb 2023, New feature requests will not be added into 2.8 and will be evaluated for future releases.

## January 25, 2023

### Attendees
* Orlix - VMware
* Vadim Bauer - [8gears Container Registry](https://container-registry.com/)

### Updates
* Most people in China are on holiday.

### Discussion Topics



## January 11, 2023

### Attendees
* Jiaolin Yang - VMware
* Orlix - VMware
* Yan Wang - VMware
* Vadim Bauer - [8gears Container Registry](https://container-registry.com/)


### Updates
* Discuss 2.8 plan
   - Initial timeline: 03 Jan 2023 -> 17 Apr 2023
   - Proposed Milestones:  
     * Feature Freeze: 06 Feb 2023  
     * Target FC: 13 Mar 2023  
     * Target RC1: 27 Mar 2023  
     * Target RC2: 10 Apr 2023  
     * Target GA: 17 Apr 2023  
   - Major items proposed:
     * Adopt OCI spec v1.1.0 - Yan Wang - The release of the OCI 1.1 specifications is planned for February 2023. - possible risk!
     * Job service dashboard phase 2
     * Cloud Event integration
   - The initial 2.8 list [here](https://github.com/goharbor/harbor/issues?q=is%3Aissue+label%3Atarget%2F2.8.0)
   - The 2.8 candidate list [here](https://github.com/goharbor/harbor/issues?q=is%3Aopen+is%3Aissue+label%3Acandidate%2F2.8.0+)

* Maintainers from BJ will not be available during Chinese New Year Holiday (21 Jan - 27 Jan). - Orlix - Message in the channel!


### Discussion Topics
* Since 2.6 Harbor isn't working in full HA mode, as there are hard dependencies on volumes in job service. See [#1320](https://github.com/goharbor/harbor-helm/issues/1320). Discussion and decision on how to regain full HA for Harbor 2.8!
* KubeCon Europe 2023 - Maintainers track - https://docs.google.com/document/d/1FXqi4n88Bv6ziTxPx8yVo8h3N7Ivlb5QG3I4l0wGhnE/edit
* VMware enlightning - https://tanzu.vmware.com/developer/tv/enlightning/29/ 
* ChartMuseum Replication - Replication of Helm Charts to Harbor from ChartMuseum. We should have support for that. See [discussion](https://github.com/goharbor/harbor/discussions/15057) & [issue #18098](https://github.com/goharbor/harbor/issues/18098) 

## December 28, 2022 
Skipped because of holiday season


## December 14, 2022
### Attendees
* Orlix [Orlin Vasilev](https://github.com/OrlinVasilev) - VMware
* Vadim Bauer - [8gears Container Registry](https://container-registry.com/)

### Updates
* Orlix - Blog for 2.7 in the oven
* Orlix - next community meeting on 28th we skip? :)

### Discussion Topics
* Intro of Sören from fastleansmart.com
* Florian/Vadim - Terraform Provider Release to [Terraform Registry](https://registry.terraform.io/) 



## November 30, 2022
### Attendees
* Orlix [Orlin Vasilev](https://github.com/OrlinVasilev) - VMware
* Vadim Bauer - [8gears Container Registry](https://container-registry.com/)
* Marcel Müller - Giant Swarm
* [Yan Wang](https://github.com/wy65701436) - VMware
* [David Caro](https://github.com/david-caro) - Wikimedia Foundation

### Updates

* Harbor v2.7 release updates -- GA 12/19/2022


### Discussion Topics

* Community Process for Feedback - https://github.com/goharbor/harbor/issues/17882 - Orlix
* Presentation of Harbor Satellite, the Harbor edge container registry – Vadim
* Add Marcel Mueller as Maintainer for harbor-operator - with the support of Giant Swarm - https://github.com/goharbor/harbor-operator/pull/990 - Orlix
- KubeCon Europe 2023 - Orlix - Harbor Maintainers track until Jan 27th 2023 -https://docs.google.com/document/d/15rgxA8kJvtQYDwfl9mDRCC_gkoFsMSyKoqPdZtusjRI/edit?usp=sharing CfP document - aiming for in-person :) - Orlix
- KubeCon Europe 2023 - In person kiosk - drop a line to Orlix if you want to be part of it - it SUPER great! - Orlix

## November 16, 2022
[View Recording on YouTube](https://youtu.be/g0Qytvz0Me0) 
### Attendees
* [Orlin Vasilev](https://github.com/OrlinVasilev) - VMware
* Stone - Vmware
* William Young - EngineerBetter
* Marcel Müller - Giant Swarm

### Updates
* Orlix - auto-assignees for PRs in main repo
* Stone - Job Service Dashboard 
### Discussion Topics

* Marcel - Harbor operator backups (changes, maintainership, ...)
* Marcel - Managing harbor configuration itself through an operator

## November 02, 2022
### Attendees
* [Orlin Vasilev](https://github.com/OrlinVasilev) - VMware
* Jiaolin Yang - VMware
* Vadim Bauer - [8gears Container Registry](https://container-registry.com/)

### Updates
* Jiaolin - v2.7 release delayed. Revised Date:
     * Target FC: 21 Nov 2022  
     * Target RC1: 05 Dec 2022  
     * Target RC2: 12 Dec 2022  
     * Target GA: 19 Dec 2022  
* Shijun Sun - Remove the Harbor email configuration
* Orlix - OVHCloud maintainers
* Orlix - Github Enterprise subscription

### Discussion Topics
* Vadim - Semantic Versioning of Harbor
* Orlix - KubeCon CfP :)
* Orlix - Maintainers meetup on Monday for PRs review
* Orlix - jfrog support for proxy

## October 19, 2022
### Attendees
* [Orlin Vasilev](https://github.com/OrlinVasilev) - VMware
* Shengwen Yu - VMware
* David Caro - Wikimedia Foundation
* Shrikanth ND - MBRDI
* [Vadim Bauer](https://github.com/Vad1mo) - 8gears Container Registry 

### Updates
* Orlix - KubeCon NA22 - Harbor on keynote project update
* Orlix - Hacktoberfest
* Chenyu - Demo for replication chunk

### Discussion Topics
* [Orlix] - KubeCon Europe 2023 - CFP Closes: 11:59 PM Pacific Standard Time (PST), Friday, 18 November 2022 
  https://events.linuxfoundation.org/kubecon-cloudnativecon-europe/program/cfp/ 
* [Orlix] - 30 min dedicated time every Monday to review PRs(Contributors engagement)
* Orlix - https://github.com/goharbor/harbor/pulls?q=is%3Apr+is%3Aopen+sort%3Aupdated-desc+apptainer
* Orlix - watch maintainers channel
* Orlix - more good first issues
## October 5, 2022
China Holiday

## September 21, 2022

### Discussion Topics
* [Chenyu] Proposal - [Replication copy by chunk](https://github.com/goharbor/community/pull/202)
* [Orlix] - KubeCon
   * 2.5 Cosign
   * 2.6 Cache Layer - https://github.com/goharbor/perf/wiki/Cache-layer
   * 2.6 CVE Export - blog post info
* [Jiaolin] - China National day - Oct 1-7

### Attendees
* Orlin Vasilev - VMware
* Chenyu Zhang - VMware
* Jiaoling Yang - VMware
* Miner Yang - VMware
* Shengwen Yu - VMware
* Yan Wang - VMware


## September 7, 2022

### Discussion Topics
* [Jiaolin] Harbor [v2.6.0](https://github.com/goharbor/harbor/releases/tag/v2.6.0) was released on 08/29/2022. 
* [Jiaolin] - v2.7 plan
   - 2.7 timeline is tentatively below.  
     * Target FC: 07 Nov 2022  
     * Target RC1: 21 Nov 2022  
     * Target RC2: 05 Dec 2022  
     * Target GA: 12 Dec 2022  
   - Check the list [here](https://github.com/goharbor/harbor/issues?q=is%3Aissue+label%3Atarget%2F2.7.0)
* [Prahalad Deshpande](https://app.slack.com/team/URAHD19ME) - A walkthrouh on devloping Harbor with GitPod.
* [Pratik Raj](https://github.com/rajpratik71) - DIscussion on https://github.com/goharbor/harbor/pull/16969

### Attendees
* [Prahalad Deshpande]
* [Pratik Raj](https://github.com/rajpratik71)
* Vadim Bauer (8gears container registry)

## August 24, 2022

### Discussion Topics
* [Jiaolin] - v2.6 Status - Delay, because of CVE in one of the base images. New release date kalendar week 35. 
* [Jiaolin] - [Result](https://github.com/goharbor/harbor/discussions/15057#discussioncomment-3400200) of Chartmuseum deprecation vote. A majority of Harbor maintainers have voted to deprecate the Chartmuseum feature in the 2.6.0
* [Jiaolin] - [Result](https://github.com/goharbor/harbor/discussions/16612#discussioncomment-3400189) for Notary v1 deprecation Vote. A majority of Harbor maintainers have voted to deprecate the Notary feature in the 2.6.0
* [Vadim] - Harbor at KubeCon: Maintainer Track is virtual, Kiosk at Kubecon, Virtual Office Hour. 
* [Rafaela] - [KICS](https://github.com/Checkmarx/kics) scanner adapter - Questions regarding integration with Harbor


### Attendees
- Vadim Bauer (8gears container registry)
- Jiaolin Yang (VMware)
- Rafaela Soares (KICS)
- Shengwen Yu

## August 10, 2022

### Discussion Topics
* [Jiaolin] - v2.6 Status - Release 15th august.
* [Jiaolin] - Vote for Chartmuseum component deprecation - https://github.com/goharbor/harbor/discussions/15057 
* [Jiaolin] - Vote for Notary v1 deprecation https://github.com/goharbor/harbor/discussions/16612
* [Jiaolin] - KubeCon + CloudNativeCon - in person Kiosk,  TBD by friday in person or virtual Maintainer track 
* [Vadim] - Security Audit Results

### Attendees
- Jiaolin Yang (VMware)
- James Hewitt (IBM)
- Vadim Bauer (8gears container registry)

---
## July 27, 2022

### Discussion Topics
* [Vadim Bauer/Orlix] - The team/org behind the [Harbor Terrafrom Provider](https://github.com/BESTSELLER/terraform-provider-harbor) is looking for someone to take over the ownership of this provider. Who from the community is interested?
 - Update - it's under our org now: https://github.com/goharbor/terraform-provider-harbor
* [Orlix] - https://github.com/goharbor/community/blob/main/proposals/feature-lifecycle-and-deprecation - please take a look and be aware of the process 
* [Orlix] - Release 2.6 delayed to 15th August - Invite Community to be part of the release!!
* [Orlix/Prahalad/Yan Wang] - Blog for 2.6 Blog CVEs/Cache - google docs for release LINK
* [Prahalad] - CSV Export of CVEs from Harbor
* [Orlix] - Offline until September 15th!!! Vadim will lead the meetings or someone from Beijing team! :) THANK YOU!
* [Jiaolin] - Chart museum depreciation - https://github.com/goharbor/harbor/discussions/15057 add dates into the discussion and link to tool https://github.com/goharbor/harbor/tree/main/tools/migrate_chart (sync with Roger)
* [Orlix] - deprecation - policy and wiki into the release notes - updated: not available at the moment!

### Attendees
- Orlin Vasilev (VMware)
- Prahalad Deshpande (VMware)
- Jiaolin Yang (VMware)

---


## July 13, 2022

### Discussion Topics
* [Vadim Bauer] - The team/org behind the [Harbor Terrafrom Provider](https://github.com/BESTSELLER/terraform-provider-harbor) is looking for someone to take over the ownership of this provider. Who from the community is interested?
* [James Hewitt] - I'd like to know if other people see a need for sparse manifest support (being able to mirror a partial set of platforms using image indexes, without modifying the index). https://github.com/goharbor/harbor/issues/16876
* [Orlix] - https://github.com/goharbor/community/blob/main/proposals/feature-lifecycle-and-deprecation - please take a look and be aware of the process 
* [Orlix] - release 2.5.2->2.5.3
* [Orlix] - KubeCon talks
* [Orlix] - Maintainers attention on the repository
* [Vadim] - Cleanup branches
* [Orlix] - Stale Issues and PRs - reduced by 30% 
* [Yan Wang] - Release 2.6 delayed to mid august

### Attendees
- Vadim Bauer
- Orlin Vasilev (VMware)
- James Hewitt - IBM

---


## June 29, 2022
### Discussion Topics
* [Jiaolin Yang] - Release status update. 2.5.2 and 2.6\
Release Schedule of 2.6 shifted to a few days maybe one week. Probably in earlier August.
* [Daojun Zhang] - Demo audit log rotation
* [Vadim Bauer on behalf of Roger Klorese] - Deprecation Policy\
How to improve and standerdize the deprecation policiy See: [issues/16607](https://github.com/goharbor/harbor/issues/16607) and community [proposal/193](https://github.com/goharbor/community/pull/193)

### Attendees
- Jiaolin (VMware)
- Vadim Bauer
- Shengwen Yu


## June 15, 2022
### Discussion Topics
* [Chenyu Zhang] - Demo cache layer
* Follow Up PR Review Process

### Attendees
- Vadim 
- Jiaolin
- Chenyu Zhang
- DaoJun Zhang
- Manogna
- Miner Yang
- Yan Wang


## June 1, 2022
### Attendees
- Orlin Vasilev (VMware)
- Vadim 
- Jiaolin (VMware)
- Alexander Barth (Mercedes-Benz Group AG)

### Status Updates
- 

### Discussion Topics
- Harbor release 2.5.1 - new release notes - https://github.com/goharbor/harbor/releases/tag/v2.5.1
- Recap KubeCon 
- Labels (How many can we have?)
- How to improve pull requests
- Whats up with Zen Hub
- Pull Requests review
- Create a Deprecation Policy for Harbor - https://github.com/goharbor/harbor/issues/16607


## May 4, 2022
### Attendees
- Orlin Vasilev (VMware)
- Márk Sági-Kazár (Cisco ETI)
- Yan Wang (VMware)
- Diogo Guerra
- Max Xu
- POOJAS
### Status Updates
- Orlix - a bit changed plan for the community meeting

### Discussion Topics
- Orlix/Vadim - https://github.com/goharbor/harbor/pulls/SimonAlling
 - https://github.com/goharbor/harbor/pull/16795
- Márk - https://github.com/goharbor/harbor-operator/issues/843
- Márk/Orlix - Operator roadmap and release dates

## 04/20/2022
* [Orlix] - Thanks to Jiaolin for hosting this meeting, I'm sorry not able to join(maybe)!
* [Orlix] - CNCF Maintainers survey
* [Orlix] - stale GH action - https://github.com/goharbor/harbor/pull/16699
* [Orlix] - New PR template is in place please try to use it properly
* [Orlix] - Check labels and easy release notes - https://github.com/goharbor/harbor/pull/16634
* [Orlix] - KubeCon NA open for CfP until 27 May - https://events.linuxfoundation.org/kubecon-cloudnativecon-north-
america/program/cfp/#general-info - please coNsider submitting talk - I can help out! I will be there in person 95% :)
* [Jiaolin Yang] - Harbor [v2.5.0](https://github.com/goharbor/harbor/releases/tag/v2.5.0) was released on 04/11/2022.  Blog [Introducing Cosign in Harbor v2.5.0](https://goharbor.io/blog/cosign-2.5.0/)
* [Jiaolin Yang] - v2.6 plan
   - 2.6 timeline is tentatively below.  
     * Target FC: 01 Jul 2022  
     * Target RC1: 11 Jul 2022  
     * Target RC2: 18 Jul 2022  
     * Target GA: 25 Jul 2022  
   - Majorly focus on  
     * Performance Improvement - [15937](https://github.com/goharbor/harbor/issues/15937)
     * Audit Log - [16721](https://github.com/goharbor/harbor/issues/16721)
     * System Artifact - [16525](https://github.com/goharbor/harbor/issues/16525)
     * Edge Registry investigation


## 04/06/2022
* [Orlix] - Notary Depreciation discussion - https://github.com/goharbor/harbor/discussions/16612
* [Orlix] - to review for v2.6
   - https://github.com/goharbor/community/pull/159
   - https://github.com/goharbor/harbor/issues/15937
   - https://github.com/goharbor/community/pull/190
   - https://github.com/goharbor/harbor/issues/15975
   - https://github.com/goharbor/harbor/issues/16001
   - https://github.com/goharbor/harbor/issues/16587
   - https://github.com/goharbor/harbor/issues/16525
   - https://github.com/goharbor/community/pull/181 - https://github.com/goharbor/harbor/issues/16525
   - https://github.com/goharbor/harbor/issues/14987
   - https://github.com/goharbor/harbor/issues/16397
   - https://github.com/goharbor/community/pull/167 -> Proposal: Image Acceleration(Apparate) #165 -> https://github.com/goharbor/acceleration-service
   - https://github.com/goharbor/harbor/issues/14552
   - https://github.com/goharbor/community/pull/159/files

--- TEMPLATE ---

## 03/23/2022
* [Orlix] - KubeCon EU 22 - in-person kiosk for afternoons volunteers wanted - SWAG ?
* [Orlix] - KubeCon EU 22 - virtual office hours - 10:30 - 11:15 CET, Wednesday, May 18, 2022
* [Orlix] - maintainer to open PR for me in here: https://github.com/cncf/foundation/blob/main/project-maintainers.csv (Tianon)
  * [Tianon] - https://github.com/cncf/foundation/pull/320 :+1:
* [Orlix] - Roger Klorese as PM: https://github.com/goharbor/community/pull/191
* [Orlix] - Update on Postgres alternatives - please join channel WG : https://cloud-native.slack.com/archives/C037VBX8U57
* [Orlix] - Inactive Maintainers
* [Orlix] - Release date for v2.5 - TBA - due to CVEs ~end of March
* [Stone] - Introduce the purge and forward audit log proposal [#190](https://github.com/goharbor/community/pull/190)
* [Orlix] - KubeCon NA 22 - Detroit - CfP is open through Friday May 27, 2022 at 11:59 PM PDT
* [Orlix, Yan] - #harbor-conf https://cloud-native.slack.com/archives/C03844123UN channel in Slack - place to discuss only conference related topics - KubeCon,OSS Summit etc...-  CfP,Maintainers Tracks, etc... - currently private will ne open soon by CNCF https://cncfservicedesk.atlassian.net/servicedesk/customer/portal/1/CNCFSD-1162

## 03/09/2022
* [Yvonnex] - Proposal 'Adapt Multiple Type of Database for Harbor' -- https://github.com/goharbor/community/pull/188
* [Orlix] - KubeCon EU Maintainers track accepted - please start prep - I can help if needed!
* [Orlix] - 2.5 Release in 2 days? - tentative March 21 - depends on Notary fix
* [Abbie] - Next SIG Docs meeting: 3/16 at 8am et
* [Orlix,Yan Wang] - Notary CVEs - https://nvd.nist.gov/vuln/detail/CVE-2022-23806 https://nvd.nist.gov/vuln/detail/CVE-2019-15562

## 02/23/2022
* [Orlin] - Welcome
* [Abbie & Orlin] - Announcing Harbor SIG Docs!
  * Intros & chat about the group goals
  * Brief Harbor overview
  * Docs tools and contributing
    * Github, [Hugo](https://gohugo.io/getting-started/installing/) 
    * [Website repo](https://github.com/goharbor/website)
  * Good first issues and projects
    * Localize Harbor interface - https://github.com/goharbor/harbor/issues/16321
    * [Good first issues](https://github.com/goharbor/website/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22)
    * [Website issues](https://github.com/goharbor/website/labels/website-improvement) - html, css, hugo related issues 
* [Prahalad Deshpande] - Presention about the proposal: https://github.com/goharbor/community/pull/181
* Release update 
  * [Abbie] - Can we move 3/11 release date?

## 26/01/2022 [Recoding](https://www.youtube.com/watch?v=sbj9UXrFyjw&ab_channel=ProjectHarbor)
* [Yan Wang] - Cosign integration demo
* [Orlix] - Harbor 2.5 release - date and announcement - Feb 11th - feature completion, March 11th - Release date!
* [Yan Wang] - Maintainers track KubeConEU'22
* [Abbie] - Announcement of the Technical Writing Working Group - After Chinese New Year celebrations

## 01/12/2022

* [Jiaolin] - 2.5 release postpone 2 weeks - March 11th
* [Orlin Vasilev] - FOSDEM 22  talk accepted Harbor - 101
* [Orlin Vasilev] - Collect 2.6 requirements - https://github.com/goharbor/harbor/discussions/16214

## 12/15/2021

* [Chenyu Zhang] - Proposal 'Asynchronous update of artifact's pull_time and pull_count' https://github.com/goharbor/community/pull/183
* [Orlin Vasilev] - Update on the GOVERNANECE.md - https://github.com/goharbor/community/pull/180
* [Orlin Vasilev] - FOSDEM CFP opened "devroom containers" KubeCon EU closes in 2 days
* [Orlin Vasilev] - Docs Working Group starting January!

## 12/01/2021

* [Stone Zhang] - Discuss issue https://github.com/goharbor/harbor/issues/15963
* [Chenyu Zhang] - Demo https://github.com/goharbor/perf/wiki/How-to-setup-a-monitoring-environment
* [Orlin Vasilev] - Peritus.io is added to the channels soon we can use it!
* [Orlin Vasilev] - FOSDEM CFP opened "devroom containers"
* [Orlin Vasilev] - Update on the GOVERNANECE.md - https://github.com/goharbor/community/pull/180
* [Vadim Bauer] - https://github.com/szlabs/harbor-automation-4k8s - maybe Steven Zou can share thoughts on that repo
* [Vadim Bauer] - https://github.com/container-registry/awesome-harbor

---
## 11/17/2021

* [Xianghui Feng/Zhaoyan Xu] - Arksec Scanner Adapter for Harbor Registry.
* [Orlin Vasilev] - Vadim Bauer promoted to maintainer! Hurray!
* [Orlin Vasilev] - Usage of [Peritus.AI] - https://github.com/goharbor/community/issues/179
* [Orlin Vasilev] - Conferences - KubeCon China/EU, FOSDEM - maintainers track
* [Orlin Vasilev] - maintainer
* [Orlin Vasilev] - swag!
* [Alex Xu] - 2.5 release - https://github.com/orgs/goharbor/projects/1 - release date Jan/Feb 2022

---
## 11/03/2021

* Orlin Vasilev - Office Hours
* Vadim Bauer - OIDC login issues; Harbor Edge

---

## 10/20/2021

* [Santhosh Srinivasan] - [Peritus.AI](https://peritus.ai/): Community Intelligence Platform for Cloud Native Technologies
* [Orlin Vasilev] - Nominate Vadim Bauer for Maintainer
---

## 10/6/2021

* Cancelled: https://lists.cncf.io/g/harbor-users/message/230

---

## 9/22/2021 

* [Jiaolin Yang] - v2.4 status update
* 

---

## 9/8/2021 

* [ Qian Deng ] - Demo 'Tracing'
* [ Shengwen Yu ] - Demo 'Stop Scan Job'
---

## 8/25/2021 

* [ Ziming Zhang ] - Harbor Operator v1.2.0 plan
* [ Shengwen Yu ] - Proposal 'Stop scan job'; https://github.com/goharbor/community/pull/173
* [Alex Xu] - Nominate Tianon Gravi as New maintainer
---

## 8/11/2021 

* [ Qian Deng ] - Proposal 'add tracing'; https://github.com/goharbor/community/pull/171
* [ Yan Wang ] - Proposal 'cosign integration'; https://github.com/goharbor/community/pull/172
---


## 7/28/2021 

* [person presenting] - Topic + description
* [ Orlin Vasilev ] - New Orgs to Contribute; More often release notifications and process
---


## 7/14/2021

* [Alex Xu] - 2.4 plan and roadmap update
* [Daniel Jiang] - Talk about issue [Harbor Version Upgrade from 2 to 2.2 Causing Key Issue](https://github.com/goharbor/harbor/issues/14932)
* [Daniel Morinigo from Alauda] - Update the status of Harbor ARM release.
* [Orlin Vasilev] - Streaming Community Meetings in YouTube?

## 6/30/2021

Harbor community meeting

* 2.3 release!

## 6/16/2021

Harbor community meeting

* Proposal:[Image Acceleration(Apparate)](https://github.com/goharbor/community/pull/165)
* PR: [Robot account replication](https://github.com/goharbor/harbor/pull/14905)

## 6/2/2021

Harbor community meeting

* Proposal:[Backup Hosting Harbor Images in TCR](https://github.com/goharbor/community/pull/166)
* upcoming v2.3 release 
* v2.4 feature requests

## 5/19/2021

Harbor community meeting

* Harbor Operator v1.0.0 brief introduction and next plan
* Proposal:[Replication bandwidth limit](https://github.com/goharbor/community/pull/163)


## 4/21/2021

Harbor community meeting

* Kubecon maintainers track session on May 5 - https://sched.co/iE6X
* Kubecon office hours on May 4/5/6
  - May 4, 2:00 PM (CEST): https://community.cncf.io/events/details/cncf-cncf-project-office-hours-presents-harbor-project-office-hours/
  - May 5, 2:00 PM (CEST): https://community.cncf.io/events/details/cncf-cncf-project-office-hours-presents-harbor-project-office-hours-1/
  - May 6, 2:15 PM (CEST): https://community.cncf.io/events/details/cncf-cncf-project-office-hours-presents-harbor-project-office-hours-2/
* Docs process Improvements. https://github.com/goharbor/harbor/issues/14590
* Proposal for build multi arch images. https://github.com/goharbor/community/pull/159



## 4/7/2021

Harbor community meeting

* JobService Metrics & Metrics dashboard sample
* kubecon maintainers track session on May 5
* Template PR https://github.com/goharbor/harbor/pull/14271
* Kubecon session - https://sched.co/iE6X



## 3/24/2021

Harbor community meeting

* declarative config
* nydus integration demo




## 3/10/2021

Harbor community meeting

* [Jonas PR on project maintainer](https://github.com/goharbor/community/issues/115)


We’re delighted to announce the general availability of [Harbor v2.2](https://github.com/goharbor/harbor/releases/tag/v2.2.0).  With notable features such as

* Multi-projects scoped robots
* Prometheus-driven telemetry
* Proxy caching capability extended to GCR, Quay.io, ECR, & ACR
* OIDC auth admin group support, achieving parity with LDAP auth
* Dell EMC ECS S3 storage support
* Aqua CSP Enterprise Scanner Integration
* Clair image scanner deprecated

2020 was a big year for Harbor, chock full of highlights including

* 1st VMware-originated project to graduate from CNCF; started in VMware Beijing R&D 2016
* Project stats as of today: 14.1k Github stars, 143 releases, 14 maintainers across 5 companies, 3.6k forks
* 1st OSS registry to fully support OCI specs
* 18 OSS releases in 2020 
* 1st registry to support ML (Machine Learning) on K8s artifacts such as Kubeflow data models
* Proxy Cache capability producing significant savings by reducing the effect of Dockerhub’s rate limiting
* Harbor Operator delivering HA and superior Day 2 management capabilities
* Commercial products based on Harbor - VMware Tanzu Network Registry, OVH Cloud Registry, SUSE CaaS Registry, Tencent Enterprise Registry, Rancher Registry, Container-Registry.com & more
* Adopters running Harbor in production - JD.com, Tencent, Bytedance, Huawei, China Unicom, China Mobile, Intel, Dish Network, Salesforce, Agoda, TrendMicro & many more

If you’re a user of Harbor and want to share any feedback, we’d love to hear from you here 

In 2021, the team will focus on

* Hardening the Harbor Operator; great hook for any company offering Harbor *aaS
* Harbor Lite for Edge: a lightweight registry serving workloads at edge nodes
* Increasing our involvement in Notary v2 upstream for better image provenance capabilities 
* Increasing out involvement in Docker Distribution upstream
* Strengthening ecosystem partnerships
* Improving Security posturing
* Improving performance and scalability
* Releasing an ARM64-based Harbor
Jonas PR on project maintainer

## 1/27/2021

- Introduction and demo: Harbor CLI by Hin Lam
  - Repo: https://github.com/hinyinlam-pivotal/harbor-cli
- Demo by XiangQian Li from TensorSecurity: new scanner adapter for Harbor


## 1/13/2021
- Demo: Shikhar Bajaj from VMware will share Harbor registry for mitigating against Dockerhub rate limiting

## 11/18/2020

- Proposal: [Implementation of per project IP allowlist](https://github.com/goharbor/community/pull/150)

## 11/4/2020

- Harbor container webhook demo - by Cameron McAvoy
  - [slides](https://docs.google.com/presentation/d/1XbqMYGPidvJu6BN_WSYwqRJiSnazetbNOS4zXJssYCQ/edit?usp=sharing)
  - repo: https://github.com/indeedeng-alpha/harbor-container-webhook
- Prometheus Integration update by Harbor Maintainer Deng Qian
- TGIK Episode 138 focused on Harbor - https://www.youtube.com/watch?v=gNMZOlEKJnI&list=PL7bmigfV0EqQzxcNpmcdTJ9eFRPBe-iZa&index=1&t=86s&ab_channel=VMwareCloudNativeApps
- Harbor in Kubecon North America
  - Lightning talk : [Harbor at the Edge](https://kccncna20.sched.com/event/fGWK/simplify-application-deployment-at-the-edge-with-harbor-michael-michael-harbor?iframe=no&w=100%&sidebar=yes&bg=no)
  - [Harbor - Enterprise Cloud Native Artifact Registry](https://kccncna20.sched.com/event/ekI5/harbor-enterprise-cloud-native-artifact-registry-steven-zou-daniel-jiang-alex-xu-steven-ren-vmware?iframe=no&w=100%&sidebar=yes&bg=no)
  - [Managing Cloud Native Artifacts for Large Scale Kubernetes Cluster](https://events.linuxfoundation.org/kubecon-cloudnativecon-north-america/program/schedule/)

## 8/26/2020 
- Harbor cluster operator preview demo - by Steven Zou
  - [Presentation slides](https://drive.google.com/file/d/1R6Rwr_sssg5kaycIqeTGZHWgnnfxA5AZ/view?usp=sharing)
recording : https://zoom.us/rec/share/_P1fAY3Z0H1LZLP_uQbuQJBxT7zXeaa81CMdrvYPz0hl3dQmMe_iteluPG_ioOLL?startTime=1598446889000
pw= mKE*0ebf
 
## 8/12/2020

- Replication adapter verification testing framework demo - by Ziming Zhang
- State of docker-registry (Boris Bobrov)
- v2.1 release 
  - 8/17 - RC1
  - 8/27 - RC2
  - 9/3 - GA
- Harbor for machine learning artifacts proposal - https://github.com/goharbor/community/pull/143

## 7/15/2020
- Harbor Roadmap is documented at https://github.com/goharbor/harbor/blob/master/ROADMAP.md
- releases update
  - v2.0.1 out
  - v1.10.4 out
  - v2.2 feature planning underway
- Proxy Cache Demo 


## 7/1/2020
- Harbor graduation from CNCF - https://www.cncf.io/announcement/2020/06/23/cloud-native-computing-foundation-announces-harbor-graduation/
- Sysdig Image Scanner for Harbor - https://docs.google.com/presentation/d/1qeb8TU4RMJ_IejT3GvrpIBz3oiqiU42Cjrfibt57Hiw/edit?usp=sharing
- non-blocking GC demo 
- Alvaro showed a demo of OIDC automatic onboarding of Harbor users using `email` for example. Adidas needed this work

## 6/17/2020
### Agenda
- releases update
  - v2.0.1 RC out including fixes for trivy scanner, replication, tag retention, UI
  - helm 1.4.1 will be out next week
  - good progress on v2.1 (proxy cache, non-blocking gc, p2p integration (Dragonfly, Kraken)
  - please upgrade to v1.10.3 (https://github.com/goharbor/harbor/releases/tag/v1.10.3) if you are on v1.10.1 or v1.10.2
- community updates
  - Harbor graduated from CNCF!! Woohoooo!!
- proxy cache spec  
  - https://github.com/goharbor/community/pull/144


## 6/3/2020
### Agenda
- A registry for Machine Learning workloads on Kubernetes
  - Caicloud (https://intl.caicloud.io/) present proposal for OCI-distributed artifacts
  - proxy cache spec
    - https://github.com/stonezdj/community/blob/pull_through_proxy/proposals/new/pull_through_proxy_cache.md
  - Harbor Helm 2.0 is out!!


## 5/20/2020
### Agenda
Harbor 2.0 is released!  
Harbor CNCF Webinar on May 28th, [register here](https://zoom.us/webinar/register/2815882601872/WN_dVQGhggoQXmJ1rKPugEKyg)


## 5/5/2020
### Agenda
- Go over proxy cache design at https://github.com/goharbor/harbor/issues/11658


## 4/29/2020
### Agenda
- A meeting focused on feature planning for v2.1 with Harbor maintainers
  - online non-blocking GC
    - https://github.com/goharbor/harbor/issues/10167
  - proxy cache
    - https://github.com/goharbor/harbor/issues/8082
  - external scanner pull permissions required
    - https://github.com/goharbor/harbor/issues/11574


## 4/22/2020
### Agenda
- Harbor 2.0 status update
  - RC released! https://github.com/goharbor/harbor/releases/tag/v2.0.0-rc1
- Harbor 2.1 plan introduction
  - 2.1 feature suggestions - https://github.com/orgs/goharbor/projects/1
    - non-blocking GC's proposal https://github.com/goharbor/community/pull/133
    - Proxy cache proposal https://github.com/goharbor/harbor/issues/8082
    - Support for p2p https://github.com/goharbor/harbor/issues/6890
- Harbor (core) Operator
  - [V0.5.0](https://github.com/goharbor/harbor-operator/releases/tag/v0.5.0) is available now
    - Deploy harbor stack (required + optional (Clair, ChartMuseum and Notary)
    - Delete stack
    - Update(Provision optional components)
  - Follow the [installation guide](https://github.com/goharbor/harbor-operator/blob/master/docs/installation/installation.md) to have a try
    - Feedback is welcomed
  - Great thanks to OVH team(Pierre, Jérémie and Maxime) and ZiMing from VMware Harbor team
  - Next:
    - CR per component (separate reconcile process)
    - Provide chart for deploying operator
- Harbor Cluster Operator
  - V0.5 is planned. You can check the plan items [here](https://github.com/goharbor/harbor-cluster-operator/projects/1).
  - Coding has been started
    - [PRs](https://github.com/goharbor/harbor-cluster-operator/pulls) are opened to the whole community
      - Welcome reviews!
  - You can find the related design documents in the [docs](https://github.com/goharbor/harbor-cluster-operator/tree/master/docs) folder
    - Feedback is welcomed
  - We have weekly DEV status sync meeting, you can find the minutes [here](https://github.com/goharbor/community/blob/master/workgroups/wg-operator/README.md#meetings).
- Replication adapter compatibility verification testing framework - Replication WG
  - Harbor has many replication adapters to adapt kinds of container registries
    - harbor(base)/docker registry: Wenkai Yin
    - Docker Hub: De Chen
    - Ali-ACR: Frank Kong
    - AWS-ECR/GCR: Ziming Zhang 
    - helm hub: Mingming Pei
    - hua wei SWR:  QINGDOU
    - Jfrog/quay.(io): Chengyu Zhang
    - gitlab: @lxShaDoWxl
  - Other adapters are on the way (pending)
    - TCR (Tencent container registry)
    - DTR
  - We need a way to make sure the adapters can work/still do work well with the given supporting Harbor versions
    - Harbor is upgrading
    - External registries (services) are upgrading
  - Draft ideas
    - A separate repository under goharbor
    - Setup periodical(24h) running the pipeline on top of GitHub Actions to run verification testing cases
    - Testing cases will reuse the current cases running in the nightly pipeline against GCR, Dockerhub and ECR
    - Publish daily verification testing report

    | Harbor | GCR | ECR | Dockhub | ... |
    |-------|------|-----|--------|-----|
    |1.10 | N  | Push:Y Pull:N | Y | ...|
    |2.0 | Y  | Y | Y | ...|

  - Discussion [details](https://docs.google.com/document/d/1Qu8KvxhJSIFSaeavb-IZ_Gn-B5svLyaJZB6m8xVBFM0/edit?usp=sharing)

## 4/8/2020 
### Agenda
- Harbor 2.0 status update
    - bug status till RC milestone
        - 69 opened (https://github.com/goharbor/harbor/issues?q=is%3Aissue+is%3Aopen+label%3Atarget%2F2.0.0)
        - FC build for early access and testing: https://storage.googleapis.com/harbor-builds/harbor-offline-installer-v2.0.0-build.3252.tgz 
- Harbor 2.1 plan introduction
    - 2.1 feature suggestions - https://github.com/orgs/goharbor/projects/1
    - non-blocking GC's proposal needs reviewing:
        - https://github.com/goharbor/community/pull/133 
- [CNCF SIG-Security - Harbor Project self assessment](https://docs.google.com/document/d/1OiBGl2D2kBUjLEippHUPgpZgSDTFIeCwpA6RxzQJpoc/edit)
- [P2P Working Group - Integrations Between Harbor and P2P Providers](https://docs.google.com/document/d/1Lc54kMXRi23dU_TDIljxEcmuN_gux6dqp6Rur7mCess/edit)

### Demos
- Deploy harbor to local cluster (Kind) with operator - ZiMing Zhang
    - step by step guide: https://github.com/goharbor/harbor-operator/pull/32 
        - please have a try, feedbacks are welcome!
- p2p demo - Steven Zou
    - [Overall introduction](https://docs.google.com/document/d/1Lc54kMXRi23dU_TDIljxEcmuN_gux6dqp6Rur7mCess/edit?usp=sharing)

### Discussion Topics:
-


## Before 2020

> previously used tabular meeting format 


|      Scheduled Time    |   Speakers   |  Attendees   |     Conf Recording   |                 Main Topic              |  Followup  |
|------------------------|--------------|--------------|----------------------|-----------------------------------------|-----------|
| 2019/09/25 |  @stevenr || [Recording] | community update, Harbor security process udpate, 1.10 feature demo - pluggable scanner, talk by Josh Dolitsky about "From ChartMuseum to Harbor" ||
| 2019/08/28 |  @xaleeks || [Recording](https://zoom.us/recording/share/pG6Xyc2TyEZqmytWKRkjC2fnX9EHcuSkZU5OQplvhwmwIumekTziMw?startTime=1566996466000)  | community update (Gitlab, Datadog), 1.9 release update, 1.10 release feature preview, Demo by Martin Juhl of Aperta ||
| 2019/08/14 |  @bitsf || [China Recording](https://zoom.us/recording/share/w6UhpfQ5BwFNqAmsWfK_0PFd_8I8jxB7LZjN0y8aMWKwIumekTziMw)  | upcoming community events, 1.9 planning, tag retention, quota per project, User case sharing from SongGe, User case share from Maxime  ||
| 2019/07/31 |  @heww || [China Recording](https://zoom.us/recording/share/WdOlft5X4lzXu9nTSwzlK3Zrl22g2vOCXLvqt-AWV-qwIumekTziMw?startTime=1564578451000)  | upcoming community events, 1.9 planning, tag retention, quota per project ||
| 2019/07/17 |  @bitsf || [China Recording](https://zoom.us/recording/share/j4tRARdxPnln2MUiTu9dMI2UD3KnPqQ4FIibNBhVBO-wIumekTziMw)  | upcoming community events, 1.9 planning, quota per project, webhook support, azure replication, User case sharing from caicloud  ||
| 2019/07/03 |  @heww || [China Recording](https://zoom.us/recording/share/RquB6Q5Pl_fSl6TSwPynRlUKRJ4gFysvRiSGJ-FXvNWwIumekTziMw)  | upcoming community events, 1.9 planning, System level CVE whitelist, External syslog driver, User case sharing from qihoo360 ||
| 2019/04/24 |  @steven-zou and @michmike || [China Recording](https://zoom.us/recording/share/cOzI-WGqIO7bJb3upT1cwxAnko59icH-PVEXFBbV97GwIumekTziMw)  | upcoming community events, 1.9 planning, replication to non-harbor registry demo  ||
| 2019/04/10 | @steven-zou and @michmike || [China Recording](https://zoom.us/recording/share/Km_X9jlouC_NzXTy_x2BFNoaPMtlZUVBAX2mGqBaz9qwIumekTziMw), [US Recording](https://zoom.us/recording/share/r0NGQBWAsRlq1dDMuVVu2CIzqDPX5rYKlePjuxpUBTiwIumekTziMw) | 1.8 updates, community survey updates, 1.8 features preview ||
| -- | [@mushixun](https://github.com/mushixun)| | | Introduction of feature: Registry operation analysis | |
| -- | [@yangjunsss](https://github.com/yangjunsss) |||Distribute images via decentralized P2P network ||
| 2019/03/27 | Host: @michmike || `short meeting with no recording` |v1.9 proposal collection & introduction of proposal submission process ||
| 2019/03/27 | Host: @renmaosheng | 13 |[Recording](https://zoom.us/recording/share/q3XXCv2VuPhmiyH8-sX2KVHWT4TmuaG3uhqE9cFCZAuwIumekTziMw)|v1.9 proposal collection & introduction of proposal submission process ||
| 2019/03/13 | Host: @michmike ||[Recording](https://zoom.us/recording/share/7aELbP8mDdRxOMnsH8BEKuauQx8XE_5iiUyiZOjD8KmwIumekTziMw)|Prepare script updates, Survey, 2 new maintainers, Replication Updates||
| 2019/03/13 | Host: Mia |22||Prepare script updates, Survey, 2 new maintainers, Replication Updates||
| US TimeZone: 2019/02/27 08:00-08:30 AM(PST) | Host: [@michmike](https://github.com/michmike) ||[Recording](https://zoom.us/recording/share/kv1pGufDoe0k3Am2Wad5CQZJUWRJs84bXbkb8SpVXruwIumekTziMw)|1. Discussion about the requirements of changing governance model 2. DEV progress updates for the features included in the V1.8| |
| CHINA TimeZone: 2019/02/27 21:00-21:30(UTC+8) | Host: [@wang yan](https://github.com/wy65701436) |22|[Recording](https://zoom.us/recording/share/r9yAq3gKQ4z6zhHtORTCCHu3tiwGAFACd060ijRQIm-wIumekTziMw)|1. Discussion about the requirements of changing governance model 2. DEV progress updates for the features included in the V1.8 3. Events update||
| 2019/01/23 06:00-06:30 AM(PST)/21:00-21:30 (UTC+8)| Host: [@steven-zou]([@steven-zou](https://github.com/steven-zou)) |18|[Recording](https://zoom.us/recording/share/DAo6M0Gv9h7KRlRCmAEH7lj_tqQQNHB_ZAq2KQALIDqwIumekTziMw?startTime=1548250019000)|Share some DEV progress/updates/demos of the features included in the release V1.8 by the feature owners||
|2019/01/09 06:00-07:00 AM(PST)/21:00-22:00 (UTC+8)|Host: [@wenkai yin](https://github.com/ywk253100) Speaker: [@steven-zou](https://github.com/steven-zou)|30|[Recording](https://zoom.us/recording/share/agWHQkgV7G4H1G722sQdvbN6WrcQTaoc9FsYiUIzNH6wIumekTziMw?startTime=1547038592000)|[[Meeting Minutes]](conf-calls/2019-01-09/minutes.md)1.harbor+dragonfly introduction and demo 2. release progress updates||
| 2018/12/26 06:00-07:00 AM(PST)/21:00-22:00 (UTC+8)| [@steven-zou](https://github.com/steven-zou) & [@reasonerjt](https://github.com/reasonerjt) |12|[Recording](https://zoom.us/recording/share/t_F2PdraDA7h8Lbmr-7TIV1gXMWQFYsShGnYfNY7VFqwIumekTziMw?startTime=1545829608000)|[[Meeting Minutes]](https://github.com/goharbor/community/blob/master/conf-calls/2018-12-26/minutes.md)Release V1.8 introduction and discussion||
|2018/11/28 06:00-07:00 AM(PST)/21:00-22:00 (UTC+8)| [@wang yan](https://github.com/wy65701436) |19|[Recording](https://zoom.us/recording/share/VobuBSKfKeeHMyzMOQVuPX6ifFiTso3CNfuJTLgcxQWwIumekTziMw?startTime=1543410923000)|Introduction & Demo: Tencent Cloud Native Platform (TCNPlatform) ||
|2018/11/07 06:00-07:00 AM(PST)/21:00-22:00 (UTC+8)|[@wang yan](https://github.com/wy65701436) & [@wenkai yin](https://github.com/ywk253100)|25|[Recording](https://zoom.us/recording/share/nL5GinGFYADmE7BpK0WcGt3vk5IizKPvHwJPuYuP7OqwIumekTziMw?startTime=1541595468000)|Harbor HA and retag/build history features demo|
| 2018/10/24 06:00-07:00 AM(PST)/21:00-22:00 (Beijing time) | [@wang yan](https://github.com/wy65701436) | 25 | [Recording](https://zoom.us/recording/share/T4uMWlhuQp4Hzlp-gX6ILpBlD7XexDkOZ40UWD6urd2wIumekTziMw?startTime=1540386198000)|[[Meeting Minutes]](https://github.com/goharbor/community/blob/master/conf-calls/2018-10-24/minutes.md) Online GC demo||
| 2018/10/10 06:00-07:00 AM(PDT)/21:00-22:00 (Beijing time)| [@steven-zou](https://github.com/steven-zou) |19|[Recording](https://zoom.us/recording/share/GbVH9evjq4GDXGN9mGC0ZFYxPeINEzQkLw26E0of6R6wIumekTziMw?startTime=1539176657000)|[[Meeting Minutes]](https://github.com/goharbor/community/blob/master/conf-calls/2018-10-10/minutes.md) KubeCon event related and goverance model workflow introduction||
| 2018/09/13 06:00-07:00 AM(PDT)/21:00-22:00 (Beijing time) | [@reasonerjt](https://github.com/reasonerjt) |16|[Recording](https://zoom.us/recording/share/TliR9KB5pD4wtoX9BTazSLcpIqM6HQCH_COMDNHKKD-wIumekTziMw?startTime=1536844010000)|[[Meeting Minutes]](https://github.com/goharbor/community/blob/master/conf-calls/2018-09-13/minutes.md) Harbor V1.7.0 plan items go through||
| 2018/09/05 06:00-07:00 AM(PDT)/21:00-22:00 (Beijing time) | [@steven-zou](https://github.com/steven-zou),[@cd1989](https://github.com/cd1989), [@stonezdj](https://github.com/stonezdj) | 19 | [Recording](https://zoom.us/recording/share/CcX6hf25ylO9lKD9PRPu2xCgxDdVZOOE099qmYD-WvOwIumekTziMw?startTime=1536152587000)| [[Meeting Minutes]](https://github.com/goharbor/community/blob/master/conf-calls/2018-09-05/minutes.md) Harbor project and community updates; Harbor V1.6 early preview (Part 2): LDAP group and replication label filter; Technical proposal discussion| n/a |
| 2018/08/22 06:00-07:00 AM(PDT)/21:00-22:00 (Beijing time)| [@steven-zou](https://github.com/steven-zou), [@moooofly](https://github.com/moooofly), [@ninjadq](https://github.com/ninjadq) | 30 | [[Recording]](https://zoom.us/recording/share/xrIpIrM9AJLRCb5LK6-ArNPYiTtimx9_jPQ3tqOywqWwIumekTziMw?startTime=1534942970000)|[[Meeting Minutes]](https://github.com/goharbor/community/blob/master/conf-calls/2018-08-22/minutes.md) **Minutes:** 1. @steven-zou gave latest updates of Harbor 2. go-cli for harbor introduction and discussion by @moooofly 3. @ninjadq from Harbor team demostrate the Helm charts management new feature of Harbor| n/a |
| 2018/08/08 06:00-07:00 AM(PDT)/21:00-22:00 (Beijing time)| @harbor team| 22 | Not Recorded |Regular meeting: Updates of Harbor donating to CNCF, GitHub repo movement progress, Harbor project updates| n/a |
|  2018/07/18 06:00-07:00 AM(PDT)| [@nlowe](https://github.com/nlowe)|7 |[Recording](https://VMware.zoom.us/recording/share/tg_0Z1WHJWDSt7v5qE7HSSJuL2eGKurA7lI1LmtupSmwIumekTziMw ) | Discuss the feature 'Keep the latest X tags, clear the old ones'|[Followups](https://github.com/vmware/harbor/wiki/Followup-steps-for-feature-'Keep-the-latest-X-tags,-clear-the-old-ones')|
| 2018/06/27 06:00-06:30 AM(PDT) |  [@kofj](https://github.com/kofj)   | 12 |[Recording](https://VMware.zoom.us/recording/share/n6Rj3klndmlMjxtkqXReIqExJJ-R5ACX3L4VLJXFhxWwIumekTziMw)|Introduce and demo image build history feature|[Followups](https://github.com/vmware/harbor/wiki/Followup-steps-for-feature-'image-build-history'-developed-by-360-team)| 
| 2018/06/20 05:30-06:00 AM(PDT) |   [@statemood](https://github.com/statemood)    | 6 |[Recording](https://VMware.zoom.us/recording/share/FHRk_lYCD0zk4vL7LXtD1OpMaOMHFVFk-bUsGgr-adewIumekTziMw )| Review incubating project 'Nowa'        |[Followups](https://github.com/vmware/harbor/wiki/Project-page-for-incubating-project-'Nuwa')|    