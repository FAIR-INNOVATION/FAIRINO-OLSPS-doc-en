Version V3.0.0
===================
Date: 2026-11-27

.. toctree::
    :maxdepth: 5


- Improved the AIRLab weld editing module.
    Path: AIRLab Software Analysis -> Engineering Module Analysis -> Weld editing

    Description: Adding segmented, continuous, and taught weld seams previously involved different operation states, and the module had become difficult to maintain. All three types now go through preprocessing before they are added, and the operation state is consistent throughout weld addition. The simpler module hierarchy reduces the maintenance effort needed to support additional special weld seam types.

- Added collision model completion to AIRLab.
    Path: AIRLab Software Analysis -> Pop-Ups and Other Pages -> Collision Model Completion

    Description: Camera-captured point clouds can now supplement parametric models, filling gaps in collision models for complex obstacle scenes. You can display the automatic ground model and adjust its height, size, and orientation to correct deviations immediately. Model parameters can now be adjusted with sliders. Models from different sources are managed in one place and can be shown or hidden individually.

- Added SLAM-based reverse modeling for small workpieces and batch modeling for 2D-like workpieces.
    Path: AIRLab Software Analysis -> Pop-Ups and Other Pages -> Welding Feature Parameter Settings

    Description: The SLAM options in Welding Feature Parameter Settings now support small workpieces and 2D-like workpieces, expanding the range of workpieces that AIRLab can model.

- Added guidance on adjusting camera capture parameters.
    Path: Camera Capture Guide

    Description: Covers camera measurement accuracy, capture recommendations for different materials, exposure time and gain ranges, and examples that pair workpiece photos with point clouds.
