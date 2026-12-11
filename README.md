This workflow is based on a complete fluid-solid finite element model in Abaqus. MATLAB reads `Job-1.inp` to extract DRM-layer data and calculate equivalent loads. The loads are mapped to the complete model in `Job-DRM-load.inp` for coupled dynamic analysis.

Software environment: MATLAB R2021b and Abaqus/Standard 2021.
MATLAB toolboxes: Parallel Computing Toolbox and Symbolic Math Toolbox.
Main program: `main.m`.

After extracting the encrypted archive, set the MATLAB Current Folder to the directory containing `main.m` and keep all supplied helper files available.

1. Create the complete model in Abaqus, including the interior domain, solid and fluid DRM element layers, and retained exterior region. Use C3D8 elements for the solid and AC3D8 elements for the fluid. Define the fluid–solid tie constraint, free-surface condition, and absorbing boundaries for the intended case.

2. Define the following sets and element-based surfaces in this complete model:

   - SOLID_DRM_ELEMENTS: solid DRM element set.
   - FLUID_DRM_ELEMENTS: fluid DRM element set.
   - DRM_B_SOLID: inner solid DRM boundary node set.
   - DRM_E_SOLID: outer solid DRM boundary node set.
   - DRM_B_FLUID: inner fluid DRM boundary node set.
   - DRM_E_FLUID: outer fluid DRM boundary node set.
   - SURF: fluid free-surface node set.
   - S_SOLID_FSI_SRC: solid-side interface surface.
   - S_FLUID_FSI_SRC: fluid-side interface surface.

   Use separate nodes on the solid and fluid sides of the interface, with coincident positions and matching surface meshes. The global `y` direction is the depth direction; `x–z` is the horizontal plane.

3. Place `Job-1.inp` and `Job-DRM-load.inp` in the `input` folder. By default, these are two copies of the same complete site model, with identical geometry, mesh, materials, sets, and surfaces. `Job-1.inp` is used for MATLAB preprocessing, while `Job-DRM-load.inp` provides the complete model for node-label mapping and subsequent Abaqus analysis. For models with many elements, `Job-1.inp` may instead be an auxiliary model containing only the solid and fluid DRM element layers to reduce computational cost and improve preprocessing efficiency. In this case, retain the required DRM sets and surface definitions, and keep the DRM-layer geometry, mesh, and material properties consistent with the complete model. Corresponding DRM nodes must have matching coordinates; their labels may differ. Keep `Mate_half space.txt` in the main program directory.

4. In `main.m`, use `Namefile = {'Job-1.inp'}` and `dir_inp = {'input'}`. Keep the complete model as the node-mapping input:
   
   target_abaqus_inp_file = fullfile(pwd, 'input', 'Job-DRM-load.inp');
   
   The default solid and fluid instance names are `Solid-DRM-1` and `Fluid-DRM-1`; change them to match the complete model in `Job-DRM-load.inp`.

5. Check the time increment, excitation, incidence angle, propagation azimuth, and free-surface condition in `main_optimized.m`. Check `Mate_half space.txt` (columns: `lambda`, `G`, `density`). When changing layer thicknesses or fluid properties, update both `main.m` and `OneDimension_FSI_AB.m` consistently. The one-dimensional background profile represents the exterior horizontal layering and must use consistent materials, coordinates, and units. The default excitation is the built-in pulse.

6. Run `main.m` in MATLAB. The program extracts the DRM-layer mesh and sets, constructs the one-dimensional background model, calculates coupled free-field responses, and maps them to the three-dimensional DRM nodes by interpolation, time shifts, and coordinate rotation. It then assembles the DRM and interface coupling matrices, calculates solid equivalent loads and fluid equivalent sources, and maps the node labels back to the complete Abaqus model.

7. The generated files are saved in `abaqus_drm_loads`:

   - drm_amplitudes.inp: load amplitude definitions.
   - drm_cloads.inp: equivalent nodal load definitions.

8. Include the generated loads in the complete model `Job-DRM-load.inp`: add `*Include, input=abaqus_drm_loads/drm_amplitudes.inp` before `*Step`, and add `*Include, input=abaqus_drm_loads/drm_cloads.inp` inside the intended analysis step, after its procedure definition and before `*End Step`. Keep the include paths accessible from the Abaqus job directory. The amplitudes use total time starting at zero; account for any preceding steps. Verify the instance names and acoustic degree of freedom (default: 8), then submit the complete model for coupled dynamic analysis in Abaqus/Standard 2021.
9. The code can be run directly to reproduce the corresponding 2D homogeneous free-field example with vertically incident P waves presented in the paper.

The source code is provided as a password-protected archive, with access details available from the corresponding author upon request.
