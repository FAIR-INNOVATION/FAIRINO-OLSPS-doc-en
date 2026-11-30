Camera Capture Guide
========================================================

Measurement Accuracy
--------------------------------------------------------

.. figure:: camera_capture/camera_planar_measurement_error.png
   :align: center
   :width: 6in

   Planar Measurement Error in the X, Y, and Z Directions

Capture Modes by Material
--------------------------------------------------------

Ordinary Workpieces (Unpolished)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Use the recommended default settings for structured light or line scan. The recommended exposure time is 40–50 and the recommended gain is 1.0–2.5.

.. list-table:: Workpiece Types and Recommended Parameters
   :header-rows: 1
   :class: full-grid-table camera-example-table
   :widths: 16 21 30 33

   * - Workpiece type
     - Actual workpiece specimen
     - Point cloud results
     - Shooting parameters

   * - carbon steel
     -
       .. image:: camera_capture/structured_light_example_1_workpiece.png
          :alt: Actual workpiece specimen
     -
       .. image:: camera_capture/structured_light_example_1_point_cloud.png
          :alt: Point cloud results
     - | Structured light mode; Exposure time: 40; Gain: 1.0

   * - carbon steel
     -
       .. image:: camera_capture/structured_light_example_2_workpiece.jpeg
          :alt: Actual workpiece specimen
     -
       .. image:: camera_capture/structured_light_example_2_point_cloud.png
          :alt: Point cloud results
     - | Structured light mode; Exposure time: 40; Gain: 1.0

   * - carbon steel
     -
       .. image:: camera_capture/structured_light_example_3_workpiece.jpeg
          :alt: Actual workpiece specimen
     -
       .. image:: camera_capture/structured_light_example_3_point_cloud.png
          :alt: Point cloud results
     - | Structured light mode; Exposure time: 40; Gain: 1.0

   * - carbon steel
     -
       .. image:: camera_capture/line_scan_example_1_workpiece.png
          :alt: Actual workpiece specimen
     -
       .. image:: camera_capture/line_scan_example_1_point_cloud.png
          :alt: Point cloud results
     - | Line-scan mode: Exposure time: 30; Gain: 1.0

Polished or Highly Reflective Workpieces
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Specular reflections can direct the laser light or projected pattern away from the camera, leaving gaps in the point cloud. Use line scan and try scanning at an angle to avoid the main direction of reflection. If reflections leave large gaps in the point cloud, try reducing the exposure time. The recommended exposure time is 30 and the recommended gain is 1.0.

.. list-table:: Workpiece Types and Recommended Parameters
   :header-rows: 1
   :class: full-grid-table camera-example-table
   :widths: 16 21 30 33

   * - Workpiece type
     - Actual workpiece specimen
     - Point cloud results
     - Shooting parameters

   * - aluminium plate
     -
       .. image:: camera_capture/line_scan_example_2_workpiece.jpeg
          :alt: Actual workpiece specimen
     -
       .. image:: camera_capture/line_scan_example_2_point_cloud.png
          :alt: Point cloud results
     - | Line Scan Mode
       | Exposure Time: 30
       | Gain: 1.0

       Note: For this highly reflective aluminum workpiece, position the camera so its optical axis is at approximately 20° to the surface or as close to parallel as possible.

   * - Highly polished carbon steel surface
     -
       .. image:: camera_capture/line_scan_example_3_workpiece.jpeg
          :alt: Actual workpiece specimen
     -
       .. image:: camera_capture/line_scan_example_3_point_cloud.png
          :alt: Point cloud results
     - | Line Scan Mode
       | Exposure Time: 30
       | Gain: 1.0

       Note: For this highly reflective aluminum workpiece, position the camera so its optical axis is at approximately 20° to the surface or as close to parallel as possible.

   * - Highly polished carbon steel surface
     -
       .. image:: camera_capture/line_scan_example_4_workpiece.jpeg
          :alt: Actual workpiece specimen
     -
       .. image:: camera_capture/line_scan_example_4_point_cloud.png
          :alt: Point cloud results
     - | Line Scan Mode
       | Exposure Time: 30
       | Gain: 1.0

       Note: For this highly reflective aluminum workpiece, position the camera so its optical axis is at approximately 20° to the surface or as close to parallel as possible.

   * - stainless steel
     -
       .. image:: camera_capture/line_scan_example_5_workpiece.jpeg
          :alt: Actual workpiece specimen
     -
       .. image:: camera_capture/line_scan_example_5_point_cloud.png
          :alt: Point cloud results
     - | Line Scan Mode
       | Exposure Time: 30
       | Gain: 1.0

       Note: For this highly reflective aluminum workpiece, position the camera so its optical axis is at approximately 20° to the surface or as close to parallel as possible.

   * - stainless steel
     -
       .. image:: camera_capture/structured_light_example_4_workpiece.jpeg
          :alt: Actual workpiece specimen
     -
       .. image:: camera_capture/structured_light_example_4_point_cloud.png
          :alt: Point cloud results
     - | Structured light mode; Exposure time: 40; Gain: 1.0

.. note::

   For black or polished workpieces, use line scan when the production cycle cannot accommodate powder spraying, scanning, and cleaning. Structured light can also be used on black workpieces with a matte or rough surface.

Adjustable Parameters
--------------------------------------------------------

Line Scan Mode
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. list-table:: Exposure Time and Gain in Line Scan Mode
   :header-rows: 1
   :widths: 19 16 17 48

   * - Parameter
     - Default Value
     - Setting Range
     - Description
   * - Exposure Time
     - 30
     - 10–40
     - A longer exposure lets the camera collect more light and produces a brighter image.
   * - Gain
     - 2.5
     - 1.0–2.5
     - Increasing the gain brightens the image. Decreasing it darkens the image.

Structured Light Mode
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. list-table:: Exposure Time and Gain in Structured Light Mode
   :header-rows: 1
   :widths: 19 16 17 48

   * - Parameter
     - Default Value
     - Setting Range
     - Description
   * - Exposure Time
     - 30
     - 10–40
     - A longer exposure lets the camera collect more light and produces a brighter image.
   * - Gain
     - 2.5
     - 1.0–2.5
     - Increasing the gain brightens the image. Decreasing it darkens the image.
