# ggseg.meshes 0.0.1.9006

## Breaking changes

- Cortical coordinates are now FreeSurfer's native axes: `x` left-right, `y`
  anterior-posterior, `z` superior-inferior. Code reading these meshes
  directly must swap axes: old `x` is now `y`, old `y` is now `-x`. Faces are
  unchanged, so atlas vertex indices still address the same vertices.

## New features

- Every mesh carries a `ggseg.formats::mesh_space()` recording its vertex
  space, hemisphere, whether coordinates are anatomical, and the mapping to
  MNI305. `pial`, `white`, `smoothwm`, `orig` and `midthickness` map by the
  identity; `semi-inflated` and `sphere` record no mapping.

## Bug fixes

- The cerebellar flatmap records `surface = "suit_flat"`, matching
  `available_cerebellar_surfaces()`.

- `get_cerebellar_flatmap()` is documented correctly: the flatmap is the first
  28,935 vertices of the 30,013-vertex SUIT pial surface, not a
  vertex-for-vertex match, and its `z` is zero.

- The cortical face table is documented as 1-based, where the ggseg.formats
  inflated mesh is 0-based. Connectivity matches; the index base does not.

- `face_index_base` is verified against the stored faces rather than stamped
  on, so a mesh cannot ship an attribute that disagrees with its own data.

- Installing or checking the package no longer asks for `freesurfer`,
  `freesurferformats`, `gifti` or `magick`. They are used only by the
  `data-raw/` scripts, which are not part of the built package.

# ggseg.meshes 0.0.1

## New features

- Cortical fsaverage5 surfaces: pial, white, midthickness, semi-inflated,
  sphere, smoothwm, orig.
- SUIT cerebellar flatmap surface.
- `get_cortical_mesh()` accesses cortical surfaces by hemisphere and type.
- `get_cerebellar_flatmap()` returns the SUIT flatmap mesh.
- `available_cortical_surfaces()` and `available_cerebellar_surfaces()` for
  discovery.
