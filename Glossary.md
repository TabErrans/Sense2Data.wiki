# A recording, a pose and a track

Suppose a person raises their right wrist while moving across the screen. To find out how far they moved across the screen, use image pixels. To find out how high the wrist moved relative to the shoulders, use local coordinates. To follow the same observation over time, select a video, a track and a keypoint.

## Frame and time

A **frame** is a decoded image. The first frame has index 0. **Seconds** is the presentation timestamp. In the synthetic `reach.mp4` clip, frame 30 occurs at 1.50 s. For recordings with uneven frame intervals, use timestamps when calculating speed. The [frame index](https://github.com/TabErrans/Sense2Data/wiki/Studio#recording-and-frame) includes empty frames.

## Detection and pose

A **bounding box** (`bbox`) is a candidate person region. A detector assigns it a score. A **pose** contains estimated landmark positions for that region. A high box score can coexist with uncertain wrist coordinates. Overlapping boxes can produce duplicate estimates.

A **keypoint** is one landmark, such as the right wrist (index 10). S2D stores 133 per pose, including facial and hand landmarks. [Confidence and visibility](https://github.com/TabErrans/Sense2Data/wiki/Studio#right-wrist) belong to individual landmarks.

## Person and track

A **person ID** is a detection index within a frame. A **track ID** (IP in Studio) connects observations over time within a video. A tracker can switch identities when subjects cross. Keep the video name with the track ID when querying [DuckDB](https://github.com/TabErrans/Sense2Data/wiki/Processing#query-the-observations).

A **period** (T) groups consecutive frames with the same number of retained detections. If one person leaves as another enters, the count can stay constant. Read [Studio's selection guide](https://github.com/TabErrans/Sense2Data/wiki/Studio) before comparing trajectories.

## Affine transformation

For each pose, S2D subtracts the shoulder midpoint, divides by shoulder span and flips the vertical axis. A wrist 50 pixels above the midpoint with shoulders 100 pixels apart has local Y = +0.5. When the shoulders coincide, the scale is undefined. [Work through the equations](https://github.com/TabErrans/Sense2Data/wiki/Mathematics#affine-transformation-for-computer-vision-data).

## Pose distance and assignment

**Match distance** is the mean Euclidean distance between corresponding finite points in two normalized poses. It is measured in shoulder widths. A null value means a new track or a fallback association. A zero value means the compared points coincide.

The **Hungarian algorithm** selects a one-to-one assignment that minimizes total cost across detections and tracks. A locally closest pair need not be part of the best joint assignment. See [Echo Pattern](https://github.com/TabErrans/Sense2Data/wiki/Tracking#assigning-tracks) for gap handling and fallback costs.

**Velocity** is the change in box center per frame, measured in image pixels. A person moving sideways with an unchanged pose can have a large horizontal velocity and a small match distance. Compare both in the [frame 214 example](https://github.com/TabErrans/Sense2Data/wiki/Studio#detection-and-tracking).

## Reproduce the example

Open a successful [CI run](https://github.com/TabErrans/Sense2Data/actions/workflows/ci.yml) and inspect the three poses in the job summary. Download the **reach-study** artifact within seven days, extract it, and open `studio/s2d_studio.html`. Use the same sample in DuckDB.

```sql
SELECT frame, seconds, track_id, x, y, x_tilde, y_tilde, confidence
FROM keypoints
WHERE video = 'reach.mp4' AND keypoint = 10 AND frame IN (0, 30, 59)
ORDER BY track_id, frame;
```
