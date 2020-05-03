The following document aims to roughly define the expectations
and interactions users should be able to have.

# Primary Screen

This is the page that is observed without any dialogs or other
content open. This should also be the result after creating a new
timeline.

## Top Bar

The following content should be observable, left-to-right:

- A _breadcrumb_ of timelines; with the
  root being the primary name of the top-level timeline.
- If in _edit mode_, there should be a "New Timeline" button,
  which creates a new document, and erases the old one.
- An _import_ button, which opens the _import dialog_.
- An _export_ button, which opens the _export dialog_.
- A _settings_ button, which opens the _settings dialog_.
- A _github link_ button, which opens a new window to the github project.
- A _download_ button, which downloads the app locally. **FIXME**


## Bottom Bar

The following content should be observable, left-to-right:

- A _zoom indicator_ button, which resets the zoom level to `100%` when clicked,
  and zooms by factors of `10%` when scrolled while being hovered.
- A _zoom out_ button, which decreases the zoom level by `10%` when clicked.
- A _zoom in_ button, which increases the zoom level by `10%` when clicked.
- A _timescale_ button, which opens the _timescale dialog_.


## Subject

This is the main content of the page - the area which holds the timespace.
From left-to-right, the following should be observable:

- If in _edit mode_, the _content editing drawer_ will be visible.
- The _current timespace_ will be in focus, in accordance with the
  current zoom level and offset.
- If in _edit mode_, the _content tree drawer_ will be visible.


# Dialogs


# Zoom

Zoom level is defined as a ratio, or percentage, where `100%` denotes that the
whole timespace's content (that is, the elements created)
is visible in the viewport (assuming left or right offset is centered),
and `200%` means only _half_ of the timespace's content is visible.

The gradient between and beyond those two points is linear.
