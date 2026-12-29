# DisneyWaitTimes

A small SwiftUI iOS app for viewing live ride wait times at the four Walt Disney World parks.

Data comes from the [Queue-Times](https://queue-times.com) API (`/parks/<id>/queue_times.json`).

## Usage

The app drills down through three levels:

1. **Parks**: Animal Kingdom, Epcot, Hollywood Studios, Magic Kingdom.
2. **Lands** in the chosen park.
3. **Rides** in the chosen land, with wait time, open/closed status and last update.

Each park page also has a search box that filters rides across all lands.

## Requirements

- Xcode with Swift 5
- iOS 15.5 or later

Open `DisneyWaitTimes.xcodeproj`, choose a simulator or device and run.

## Structure

| Path | Purpose |
| --- | --- |
| `DisneyWaitTimes/WaitTimesFetcher.swift` | Fetches and decodes queue times for a park |
| `DisneyWaitTimes/Models/` | `Park` list and the decoded `ParkQueueTimes`, `Land` and `Ride` types |
| `DisneyWaitTimes/Views/` | SwiftUI views for parks, lands, rides and search |
| `DisneyWaitTimes/Assets.xcassets/` | Park and land images, named by Queue-Times ID |
