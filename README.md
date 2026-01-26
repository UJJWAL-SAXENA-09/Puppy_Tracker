# PuppyTracker

## Overview

PuppyTracker is an iOS application designed to help pet owners keep track of their puppies' vital information, including daily meals, vaccination records, and overall health. This app aims to provide a centralized dashboard where all essential data about each puppy can be managed efficiently.

## Why PuppyTracker?

Keeping track of a puppy's health and daily needs is crucial for ensuring they grow up healthy and happy. However, managing this information can be challenging and time-consuming. PuppyTracker addresses this issue by offering a user-friendly mobile app that allows pet owners to:

- Monitor daily meal intake
- Track vaccination schedules
- Manage and view detailed information for each puppy

By consolidating all this information into one app, PuppyTracker makes it easier for pet owners to ensure their puppies receive the care they need.

## Features

- **Add New Puppy**: Easily add new puppies to your dashboard by entering their details and uploading a photo.
- **Daily Meal Tracking**: Log and monitor your puppy's daily meals to ensure they are eating properly.
- **Vaccination Records**: Keep a detailed record of your puppy's vaccinations and get reminders for upcoming shots.
- **CRUD Operations**: Perform all necessary Create, Read, Update, and Delete operations for managing your puppies' information.

## CRUD operations

### Create
- Add new puppies with their details and a profile picture.
- Log new meal entries and vaccination records.

### Read
- View the list of all puppies with their respective details and photos.
- Check the meal and vaccination history for each puppy.

### Update
- Modify existing details of puppies.
- Update meal entries and vaccination records as needed.

### Delete
- Remove puppies from the dashboard.
- Delete specific meal entries or vaccination records.



---

By leveraging PuppyTracker, pet owners can ensure they are providing the best care for their puppies, keeping them healthy and happy as they grow.

## Repository guide

- Open [PuppyTracker.xcodeproj](PuppyTracker.xcodeproj/) to inspect the iOS project in Xcode.
- The puppy model is in [Puppy.swift](PuppyTracker/Models/Puppy.swift).
- The list controller is in [PuppyTableViewController.swift](PuppyTracker/PuppyTableViewController.swift).
- The main interface is defined in [Main.storyboard](PuppyTracker/Base.lproj/Main.storyboard).
- App icons and sample images live in [Assets.xcassets](PuppyTracker/Assets.xcassets/).
- Existing test sources are in [PuppyTrackerTests](PuppyTrackerTests/) and [PuppyTrackerUITests](PuppyTrackerUITests/).
