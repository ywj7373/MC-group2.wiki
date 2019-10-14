# Agenda

1] android version set
2] code && project convention 
3] Gamificaton ??
4] Iterations
5] Mid-term review goals

## 1] android version set
[https://developer.android.com/distribute/best-practices/develop/target-sdk](https://developer.android.com/distribute/best-practices/develop/target-sdk)

Meet Google Play's target API level requirement
When you upload an APK, it needs to meet Google Play’s target API level requirements:
New apps must target at least Android 9.0 (API level 28)
From November 1, 2019, app updates must target at least Android 9.0. Until this date, app updates must target at least Android 8.0 (API level 26)

Conclusion: We must target Android 9.0, SDK 28

## 2] code && project convention

Android Design Guidelines: https://developer.android.com/design
Git + Kotlin vs Java research: https://docs.google.com/document/d/1kgk5CfUtX9MJvyKcPmUy0TV5HgZJXwN6J8ubx_iXVzo/edit#heading=h.rn4gihlz5nax
Kotlin: https://kotlinlang.org/
Automatic style enforcer: https://github.com/pinterest/ktlint “ktlint is a single binary with both linter & formatter included. All you need is to drop it in“

## 3] Gamification

Gamification: Estimate grade based on attended or missed location reminders only (mvp)
Point system: eAttendence points style -> Estimate grade based on points recieved
Present 1p (interval of time accepted), 
Late-in 0.5p (can still get reward for still getting there), 
Absent 0p

## 4] Iterations

1st iteration - Planning
7th Oct - 13th Oct 
Scheduling, mockups, setting up project in GitHub

2nd iteration - Kickoff fundamentals: 
14th Oct - 21th Oct
Programming, starting up project, try to have a go at your task, spend time learning android, gps, notification, app usage tracking, block app, alarm, scheduled timers.

3rd iteration - Location feature, App blocking feature: 
22th Oct - 4rd Nov
Location reminder feature, app usage blocking feature, make sure to complete some core functionality for mid-term review, presentation work.

4th Nov is Presentation

4th iteration - Takeaways, fixup, full speed ahead: 
5th Nov - 16th Nov
Full speed ahead, takeaways from review.

5th iteration - Finalize features: 
19th Nov - 30th Nov
Try to finalise functionality.

6th iteration - Last chance punk: 
2nd Dec - 9th Dec
Last iteration, testing, fixing, presentation.

9th Dec is final review, code freeze

## 5] Mid-term review goals

**Location reminders should be functional**
- Create a reminder
- Send notifications
- Point system should be visible
**Core usage tracking and app blocking
- Track usage of restricted apps
- Block app temporarily for set duration
- Require time passed + step count to unblock
- Reset timer after taking a break for set duration







