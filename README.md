# Windows .NET ID OCR project: Employee Attendance Face Check with the FaceOnLive SDK

## Use case notes

Attendance flows run many times a day, so the capture has to be short and the retry message clear. A staff member who is not recognised should be able to try again without help.

Record staff clock-in and clock-out with face recognition, with liveness to stop buddy punching.

A Windows (.NET ID OCR) starter for employee attendance face check, built around the FaceOnLive SDK.

## Setup

1. Download the SDK files from [ID-Card-Passport-Recognition-SDK-Windows releases](https://github.com/FaceOnLive/ID-Card-Passport-Recognition-SDK-Windows/releases).
2. Request a license key from [FaceOnLive](https://solutions.faceonlive.si) and keep it out of source control.
3. Add the SDK following the integration guide in [ID-Card-Passport-Recognition-SDK-Windows](https://github.com/FaceOnLive/ID-Card-Passport-Recognition-SDK-Windows).
4. Start the on-premise SDK service on port 8082, activate it with your license, then start this backend and open `frontend/index.html` in a browser.

Tip: Flat surfaces and even lighting give cleaner MRZ and OCR reads.

## Why this starter

- Time and attendance terminals and mobile check-in
- Liveness check against photo or video spoofing
- Works offline on site devices
- Built on the [FaceOnLive SDK](https://github.com/FaceOnLive/ID-Card-Passport-Recognition-SDK-Windows), written in C#
- Includes a browser capture page in `frontend/` and a backend in C#

## Prerequisites

- .NET SDK
- Windows 10 or Windows 11
- The FaceOnLive ID Card and Passport package

## Related SDKs

- [Face Recognition SDK](https://solutions.faceonlive.si)
- [Face Liveness Detection SDK](https://solutions.faceonlive.si)
- [ID Card and Passport Recognition SDK](https://solutions.faceonlive.si)

## Files

```
face-staff-attendance-windows-id-ocr/
├── README.md
├── .gitignore
├── Program.cs
├── Controllers/VerifyController.cs
├── Services/DocumentReader.cs
├── EmployeeAttendanceFaceCheck.csproj
├── frontend/index.html
├── frontend/styles.css
└── frontend/app.js
```

## Handling data safely

- Never commit license keys, secrets or customer images.
- Test liveness and matching with consented test data only.

This is a starting point, not a finished product. Tune the match and liveness thresholds to your own risk policy.
