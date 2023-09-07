## Index

- Introduction: current UI
- 1 — Window management
  - 1.0 — Concerns
  - 1.1 — Proposal: window management flexibility
  - 1.2 — Persistence
  - 1.3 — Window handle
  - 1.4 — Proposal: vertical alignment
  - 1.5 — Proposal: enlarge workspace
- 2 — Tabs
  - 2.0 — Concerns
  - 2.1 — Proposal: tabs on the side
  - 2.2 — Proposal: tabs and windows
  - 2.3 — Proposal: sorting criteria
  - 2.4 — Proposal: tab customisation
- 3 — Library
  - 3.0 — Concerns
  - 3.1 — Proposal: reorganize Library
  - 3.2 — Proposal: search
- 4 — Web apps
  - 4.0 — Concerns
  - 4.1 — Alternative proposal: tray
  - 4.2 — Alternative proposal: pinned tabs
  - 4.3 — Alternative proposal: right side
- 5 — Content
  - 5.1 — Proposal: New Tab page
  - 5.2 — Proposal: Zoom buttons
- 6 — Summary
- 7 — Planning

## Introduction: current UI

Browser window and tray.


![456fb0e1-1b84-4080-9e52-fc3cb23902b8](https://github.com/Igalia/wolvic/assets/1412060/9b293acc-0c3d-4824-a6b5-2c50f5c2845f)



Windows are placed on a cylinder around the user. 

Up to 3 windows can be open at the same time.

![accae12e-1039-45a4-b41f-f11805e69019](https://github.com/Igalia/wolvic/assets/1412060/87ea95c3-2008-4fa9-b1d3-1a2e17d815ff)


If we "unroll" that cylinder, we get:


![96a04e70-0de4-4361-b1db-3006070971f9](https://github.com/Igalia/wolvic/assets/1412060/5c9618e2-ed3c-49ae-8066-e1f4faf85105)


## 1 — Window management


### 1.0 — Concerns

There is limited control over browser windows.

The maximum number of windows is limited to 3, regardless of their size.

Regular windows:


![7454afc0-9c82-4ada-bf70-78950145748d](https://github.com/Igalia/wolvic/assets/1412060/8e3b4766-0184-4d3f-af5b-a04e5d8831e7)

Small windows:


![4989731a-e45e-412a-b28c-962177cdba0b](https://github.com/Igalia/wolvic/assets/1412060/9d5576ed-865e-438b-9188-d6bd24d55257)

Windows only grow upwards and can not be aligned vertically.

![8af34436-0d4a-4fee-a3ab-b5abfd379585](https://github.com/Igalia/wolvic/assets/1412060/706a03f3-5a70-4d2c-ba22-7defe28a693e)


Windows can only be placed side by side.

Windows are situated at a fixed distance; it is not possible to move windows "farther".

It is possible to reorder windows, but the UI is a bit confusing.


### 1.1 — Proposal: window management flexibility

Allow more flexibility when placing windows around the user.

One approach could be to divide the cylinder in smaller sections and allow a window to span several of these.

This is just an attempt to illustrate this idea:

![ff2975f5-f90a-4ae2-ba49-da446ebdbd5c](https://github.com/Igalia/wolvic/assets/1412060/184598b4-eb5c-48b0-b7e8-7aa1038edec6)



If we "unroll" the cylinder:

![1db4cfe0-32a8-4141-bdb9-245795c16483](https://github.com/Igalia/wolvic/assets/1412060/19e258eb-c0c7-4b56-8ee8-830f05f81718)


### 1.2 — Persistence

The number of windows and their placements are preserved between executions of the app.

This functionality is already available in Wolvic, but it will need to be extended to cover more complex windows layouts.

### 1.3 — Window handle

Provide functionality in the top bar that allows for the direct manipulation of windows.

The top bar includes a handle so windows can be "grabbed" and moved in the space, as well as a button to close the window.

One possible way to implement this could be with a bar above the window, like other VR enviroments do:


![](https://github.com/Igalia/wolvic/assets/1412060/f7b7f945-de6e-4ec8-a807-a30376456af4)



#### Question: "reorder" mode?


"Reorder" mode: our current reizing mode could be extended so it also allows you to resize and rearrange the windows in the workspace.

Closing and moving windows should be doable without entering this mode, so the most common cases for window management are more reachable.


### 1.4 — Proposal: vertical alignment

Make it possible to align windows vertically:

![e9565d99-b863-42dd-9525-50ebca095134](https://github.com/Igalia/wolvic/assets/1412060/0fac2763-0a3e-4894-a131-4d02b18a7483)



### 1.5 — Proposal: enlarge workspace

Let the user make the cylinder wider, allowing for more and larger browser windows.

![91742b77-4686-4ed1-a8c3-f4ce2467ac90](https://github.com/Igalia/wolvic/assets/1412060/0ba4edc7-2bbf-4d23-8607-02f16f86c035)



## 2 — Tabs

### 2.0 — Concerns

#### Switching between open tabs

Switching between tabs requires users to:

- click to open the Tabs dialog
- find the desired tab
- click on it

This makes it difficult to identify which tabs are currently open and switch to them.

#### Tabs and windows

The list of tabs includes all open tabs in all the windows.

Clicking on a tab which is another window will brings that tab to the current window. 

When you close a window, you only close the one tab that it was showing.


#### Sorting criteria

Currently our list of tabs is sorted by the most recently used, causing the entire list to be rearranged every time a new tab is selected.

### 2.1 — Proposal: tabs on the side

My suggestion it to position the list of tabs on the side of the window, within the user's peripheral vision. This would make it easier for users to see which tabs are open without obstructing the page they are currently visiting.

![2d7055ca-c170-45f1-9f6d-bd66a539e4a4](https://github.com/Igalia/wolvic/assets/1412060/c4d144a8-c962-4d7c-adcc-051ece837104)


#### Question

Are tabs in non-active windows always visible? (See section 7 for a comparison)



### 2.2 — Proposal: tabs and windows

**Associate each tab with a window**, which is more similar to how browser windows work on other platforms.

**Drag tabs** to another window to move them. Drag tabs to an emtpy space to open a new window there.



### 2.3 — Proposal: sorting criteria

**Customize the criteria for sorting tabs**.

### 2.4 — Proposal: tab customisation

**Customize tab behaviour**: allow users to choose between the current system, tabs on the side, and tabs on top of the window.

#### Question

For simplicity and performance, currently we pause media playback when the user leaves a tab. Would it be fine to preserve this behaviour?

If you wanted to e.g. have music playing in the background, you would need to have that website open in another window. Perhaps that would be fine? It seems to fit well with the idea of some webapps being always visible in smaller side windows.

## 3 — Library

### 3.0 — Concerns

The Library is available from the tray and includes different kinds of stuff: bookmarks, downloads, history, extensions, etc.

It might not be obvious to the user that she has to open the "Library" to reach any of this.

It is also not obvious what is the relationship between each type of content in the Library.

### 3.1 — Proposal: reorganize Library

Break up the Library and move its components to different places, where each of them makes more sense:

- **Bookmarks** are accessible from the main UI and also from the New Tab page
- **Downloads** are directly accessible from the main UI
- **History** becomes a section in the Bookmarks (?) and is also accessible through the URL/search bar
- **Web Apps** are configurable from the app launcher UI (see below)
- **Extensions** in Settings

### Bookmarks and Downloads

The Library button is replaced by direct access to Bookmarks and Downloads.

![](https://github.com/Igalia/wolvic/assets/1412060/8041477d-549e-4033-9de6-ce736005e509)


### History

History becomes one section in the Bookmarks.

![](https://github.com/Igalia/wolvic/assets/1412060/02744ee7-0d94-42a6-86ec-40874f654266)



(It also remains accessible through the URL/search bar.)

### Web Apps

The list of Web Apps is always available from a launcher (see below), which includes an _Edit_ button that opens the UI that is currently in the Library.

### Extensions

Extensions get their own section in the Settings.

### 3.2 — Proposal: search

We already have search functionality for bookmarks, but at the moment we just use it for suggestions in the URL bar.

The downloads storage also supports search, so it wouldn't be hard to add that functionality to the UI. Same for the history.

## 4 — Web apps

### 4.0 — Concerns

We are not making the most out of Web apps yet: they need to be easily available and present themselves as if they are "real" apps.

Web Apps should be available from an "App launcher" that makes them look as if they are real apps.

We are still deciding where this element would be. The following are some possibilities.


### 4.1 — Alternative proposal: tray

Web apps are presented as launchers in the tray. This can be similar to the new system tray on Oculus.


![57593712-3025-4038-9ac1-add1d14f2ca0](https://github.com/Igalia/wolvic/assets/1412060/02e68108-e7bd-4004-97a5-c059b4773df5)




This is one possibility, just for illustration:

![](https://github.com/Igalia/wolvic/assets/1412060/19e93a64-8525-4fa9-9e9e-cfa3683243ac)


The idea is that the user would open webapps from these launchers (or focus them if they are already open) and then handle the websites as another window/tab.

Note the Edit button on the bottom right: it would open the UI to configure the list of Web Apps.

### 4.2 — Alternative proposal: pinned tabs

Web apps are "pinned tabs" in the tab list, like in the desktop. Clicking an Web App links works pretty much like clicking a regular tab.

![34bba4a2-9ad0-41f3-a49b-719fee5dc7e6](https://github.com/Igalia/wolvic/assets/1412060/7c5f496b-e11d-4469-8000-475929ef9a1b)



### 4.3 — Alternative proposal: right side

Similar to the previous one, but Web App links are placed along the right side of the window.


![40d8a54f-b11d-4af9-b839-f5a23418f8c4](https://github.com/Igalia/wolvic/assets/1412060/9ee58f3a-c9fa-47cc-a4f9-4ab1d21721c3)




## 5 — Content

### 5.1 — Proposal: New Tab page

A New Tab page is a good place to have a search bar, links to the most used sites, bookmarks, etc. and it also gives us a good place to notify the user when the version is updated.

For example, this is how Firefox does it:


![46174bc4-252d-4073-9ba8-6bb1bc999c28](https://github.com/Igalia/wolvic/assets/1412060/231d72bb-cf90-42c1-83ab-94d1eb5888f3)


### 5.2 — Proposal: Zoom buttons

Once we have completed the migration to Chromium, we will be able to include zoom buttons in the UI.

It might also be interesting to have a gesture for zooming in and out, e.g. getting your index fingers closer or father apart.
 
![](https://github.com/Igalia/wolvic/assets/1412060/00806749-84b2-49ae-aa61-368bc46c5176)




## 6 — Summary

A vision of how some of the ideas above could be combined to evolve the UI of Wolvic:

![](https://github.com/Igalia/wolvic/assets/1412060/d7f35677-30fc-423f-b4f0-7d1b75a03087)



An alternative where the tab lists of non-active windows are hidden:

![](https://github.com/Igalia/wolvic/assets/1412060/cd56b801-6a31-4eca-b81f-43e72a1f6b7a)

