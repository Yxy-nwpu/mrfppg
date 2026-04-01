# MRFPPG

#### Overview
MRFPPG is a runnable package for multi-resolution, feature-preserving particle generation from STL geometries. It provides both CPU and GPU executables and uses `case/case.xml` to control geometry input, particle size, feature handling, optimization, and local refinement regions.

#### Package Layout
- `PartoX.m2p_V0.1.0_Release` is the CPU executable.
- `gpu` is the GPU executable.
- `case/case.xml` is the runtime configuration file.
- `case/stldata/` stores the STL geometry files referenced by `case.xml`.
- `outdata/` stores generated particle results.

The repository layout is:

```text
MRFPPG/
├── PartoX.m2p_V0.1.0_Release
├── gpu
├── case/
│   ├── case.xml
│   └── stldata/
│       └── *.stl
└── outdata/
```

#### Runtime Requirements
1. Linux OS
2. OpenMP runtime
3. NVIDIA driver and CUDA runtime for `./gpu`

#### Instructions
1. Place the executable and the `case/` folder in the same working directory.
2. Update `case/case.xml` and the STL files in `case/stldata/` as needed.
3. Run the executable from the repository root:

```bash
./PartoX.m2p_V0.1.0_Release
# or
./gpu
```

4. Results will be written to `./outdata/`.

Typical output files include:

- `particle_step_*.vtu`
- `particle_step_*.pvtu`
- `particle*.pvd`
- `sph/case/case.particle.sol0`

#### Configuration File
`case/case.xml` provides parameters for particle generation, optimization, and refinement.

| Parameter | Explanation |
| --- | --- |
| `print_info/h` | Output particle support radius |
| `print_info/id` | Output particle index |
| `print_info/phase_id` | Output particle phase id |
| `print_info/reftag` | Output refinement tag |
| `in_path` | Input STL directory. Empty means `./case/stldata/` |
| `out_path` | Output directory. Empty means `./outdata/` |
| `cell_size` | Base particle size |
| `thread_num` | Number of OpenMP threads |
| `feature_line` | Enable feature-line extraction |
| `feature_threshold` | Feature threshold coefficient |
| `feature_id` | Feature particle id |
| `opt_surface` | Enable surface-particle optimization |
| `opt_surface_step` | Number of surface optimization iterations |
| `opt_surface_rm_coeff` | Surface particle removal coefficient |
| `opt_inside` | Enable inside-particle generation and optimization |
| `opt_inside_step` | Number of inside optimization iterations |
| `opt_inside_rm_coeff` | Inside particle removal coefficient |
| `opt_layer_num` | Number of inside optimization layers |
| `cell_ratio` | Resolution scaling factor for each geometry |
| `p_inside` | Whether to generate inside particles |
| `p_surface` | Whether to generate surface particles |
| `phase_id_surface` | Surface particle phase id |
| `phase_id_inside` | Inside particle phase id |
| `geometry_list` | STL filenames |
| `booleans` | Boolean operation matrix between geometries |
| `multi_resolution/Lmax` | Maximum refinement level |
| `multi_resolution/level_ratio` | Particle-size ratio between neighboring levels |
| `multi_resolution/domain_min_glbl` | Global bounding-box minimum corner |
| `multi_resolution/domain_max_glbl` | Global bounding-box maximum corner |
| `simple_refinement_region/type` | Refinement region type, for example `SRR_AABB_IN` |
| `simple_refinement_region/level` | Target local refinement level |
| `simple_refinement_region/padding` | Padding cells around the refinement region |
| `simple_refinement_region/box_min` | Minimum corner of the refinement box |
| `simple_refinement_region/box_max` | Maximum corner of the refinement box |

#### Notes
- Run the program from the repository root so it can find `./case/case.xml`.
- `case.xml` must contain both `<m2p_generate>` and `<multi_resolution>` sections.
- For a single-geometry case, `booleans` can be left empty.

#### Get Help
If this package is published on GitHub, Issues can be used for bug reports and Discussions can be used for usage questions.
