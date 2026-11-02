Version V2.5.0
===================
Date: 2026-10-27

.. toctree::
    :maxdepth: 5


- Added a fast-model fine-positioning algorithm for simple workpieces with planar small-gap features;
    Path: AIRLab Software Analysis -> Engineering Module Analysis -> Fine Positioning

    Description: For workpieces with planar small-gap features, fine-positioning calculation strategies can now be selected: "Fast Model" or "Average Model". Fast Model is used by default, reducing fine-positioning calculation time by approximately 40% compared with the previous algorithm.

- Added support for groove and small-radius cylinder features;
    Path: AIRLab Software Analysis -> Pop-ups and Other Pages -> Welding Feature Parameter Settings

    Description: Expanded the range of supported welding features to include feature recognition for acute V-shaped grooves and small-radius cylindrical workpieces.

- Optimized the overall AIRLab workflow;
    Path: AIRLab Software Analysis -> Engineering Module Analysis -> Model Construction

    Description: Integrated SLAM mapping into the Model Construction module with unified model source settings. SLAM modeling programs can now be created and run automatically in Structured Light and Oscillating Line Scan modes. Workpiece Positioning has been moved before Weld Editing so that the module order follows the actual operating sequence.
