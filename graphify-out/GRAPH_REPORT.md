# Graph Report - GL  (2026-12-05)

## Corpus Check
- cluster-only mode — file stats not available

## Summary
- 1705 nodes · 2589 edges · 112 communities (85 shown, 27 thin omitted)
- Extraction: 96% EXTRACTED · 4% INFERRED · 0% AMBIGUOUS · INFERRED: 96 edges (avg confidence: 0.85)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `bc79291e`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- Community 0
- Community 1
- Community 2
- Community 3
- Community 4
- Community 5
- Community 6
- Community 7
- Community 8
- Community 9
- Community 10
- Community 11
- Community 12
- Community 13
- Community 14
- Community 15
- Community 16
- Community 17
- Community 18
- Community 19
- Community 20
- Community 21
- Community 22
- Community 23
- Community 24
- Community 25
- Community 26
- Community 27
- Community 28
- Community 29
- Community 30
- Community 31
- Community 32
- Community 33
- Community 34
- Community 35
- Community 36
- Community 37
- Community 38
- Community 39
- Community 40
- Community 41
- Community 42
- Community 43
- Community 44
- Community 45
- Community 46
- Community 47
- Community 48
- Community 50
- Community 51
- Community 52
- Community 53
- Community 54
- Community 55
- Community 56
- Community 57
- Community 58
- Community 59
- Community 60
- Community 61
- Community 62
- Community 63
- Community 64
- Community 65
- Community 66
- Community 67
- Community 68
- Community 69
- Community 70
- Community 71
- Community 72
- Community 73
- Community 74
- Community 75
- Community 76
- Community 78
- Community 79
- Community 80
- Community 81
- Community 83
- Community 85
- Community 86
- Community 87
- Community 88
- Community 89
- Community 90
- Community 91
- Community 92
- Community 94
- Community 95
- Community 96
- Community 97
- Community 100
- Community 102
- Community 110

## God Nodes (most connected - your core abstractions)
1. `Window` - 172 edges
2. `Noise` - 87 edges
3. `PlaneBase` - 83 edges
4. `Camera` - 68 edges
5. `Node_UI` - 63 edges
6. `UIRenderer` - 62 edges
7. `Texture` - 57 edges
8. `Polyline` - 55 edges
9. `ModelBase` - 47 edges
10. `PlaneRenderer` - 46 edges

## Surprising Connections (you probably didn't know these)
- `Window::_updateHoveredModel()` --references--> `PlaneRenderer`  [INFERRED]
  src/Window/draw_frame.cpp → inc/GL/Objects/Models/PlaneRenderer.hpp
- `LineRenderer::render()` --references--> `VBO`  [INFERRED]
  src/Objects/Models/LineRenderer.cpp → inc/GL/Objects/Basic.hpp
- `LineRenderer::render()` --references--> `IBO`  [INFERRED]
  src/Objects/Models/LineRenderer.cpp → inc/GL/Objects/Basic.hpp
- `LineRenderer::render()` --references--> `VAO`  [INFERRED]
  src/Objects/Models/LineRenderer.cpp → inc/GL/Objects/Basic.hpp
- `UIRenderer::_renderPlanes()` --references--> `VAO`  [INFERRED]
  src/Objects/Models/UIRenderer.cpp → inc/GL/Objects/Basic.hpp

## Import Cycles
- None detected.

## Communities (112 total, 27 thin omitted)

### Community 0 - "Community 0"
Cohesion: 0.02
Nodes (47): Window, _block_inputs, _click_inputs, _click_queue, _clicked, _cursor_diff_x, _cursor_diff_y, _cursor_is_moving (+39 more)

### Community 1 - "Community 1"
Cohesion: 0.04
Nodes (20): Noise, _cell_dist_func, _cell_dist_index0, _cell_dist_index1, _cell_grid_jitter, _cell_return_type, _cell_size_jitter, _cell_value_index (+12 more)

### Community 2 - "Community 2"
Cohesion: 0.07
Nodes (23): ModelBase, _material, _model_mat4, _rotation, _scaling, _translation, ModelBase::_computeModelMat4(), ModelBase::getAllTransformations() (+15 more)

### Community 3 - "Community 3"
Cohesion: 0.04
Nodes (16): PlaneBase, _alpha, _animation_duration, hidden, _instances, _is_playing, _looping, _relative_x (+8 more)

### Community 4 - "Community 4"
Cohesion: 0.05
Nodes (21): Node_UI, _borderWidth, _clicked, _color, _disabled, _dOffset, _focus, _held (+13 more)

### Community 5 - "Community 5"
Cohesion: 0.05
Nodes (21): UIRenderer, camera, _nodes, _plane_alpha_vbo, _plane_model_vbo, _plane_static_ibo, _plane_static_vbo, _plane_tex_offset_vbo (+13 more)

### Community 6 - "Community 6"
Cohesion: 0.06
Nodes (12): Shaders, _frag_fp, _frag_last_write, _fragment_data, life_state, _loaded, loading, _program_id (+4 more)

### Community 7 - "Community 7"
Cohesion: 0.06
Nodes (11): Camera, _fov, _position, _projection_type, _projections, _rot_angles, _view, _vps (+3 more)

### Community 8 - "Community 8"
Cohesion: 0.06
Nodes (12): Texture, _area, edit, _filepath, _frames, life_state, _loading_thread, _raw_texture (+4 more)

### Community 9 - "Community 9"
Cohesion: 0.06
Nodes (19): Callbacks, key, monitor, mouse_button, mouse_position, window_iconify, window_pos, window_resize (+11 more)

### Community 10 - "Community 10"
Cohesion: 0.05
Nodes (34): SDF_Shapes, sdArc, sdBezierCubic, sdCircle, sdCross, sdEllipse, sdHexagon, sdOrientedBox (+26 more)

### Community 11 - "Community 11"
Cohesion: 0.07
Nodes (10): Node_Text, defaultFmt, _manualAnchor, _maxStrSize, model, _renderer, _type, Node_Text::setBackgroundColor() (+2 more)

### Community 12 - "Community 12"
Cohesion: 0.11
Nodes (10): SceneGraph, _currentRenderer, _deleteNode, list, _nodeList, _uiRenderer, Node::pop(), SceneGraph::clearRenderers() (+2 more)

### Community 13 - "Community 13"
Cohesion: 0.08
Nodes (10): Node, _children, hide, _inherited_transform, _key, _label, _parent, _rd (+2 more)

### Community 14 - "Community 14"
Cohesion: 0.07
Nodes (11): Polyline, _aa_thickness, _batch, g_col, g_thick, _jopt, max_depth, mesh (+3 more)

### Community 15 - "Community 15"
Cohesion: 0.12
Nodes (18): APNGFrame, delay_den, delay_num, h, rows, vec, w, CHUNK (+10 more)

### Community 16 - "Community 16"
Cohesion: 0.08
Nodes (15): PlaneRenderer, _alpha_vbo, camera, clear_depth_buffer, _hovered, _hovered_z, _model_vbo, _planes (+7 more)

### Community 17 - "Community 17"
Cohesion: 0.09
Nodes (11): Node_Slider, _current, _len, _max, _min, model, _radius, _type (+3 more)

### Community 18 - "Community 18"
Cohesion: 0.12
Nodes (10): _callback_f, Texture::_AsyncLoading::_asyncFunction(), Texture::create(), Texture::createCellularNoise(), Texture::createRenderTarget(), Texture::_internalEdit(), Texture::loadImage(), Texture::setTextArea() (+2 more)

### Community 19 - "Community 19"
Cohesion: 0.14
Nodes (12): Shaders::getUniformLocation(), Shaders::setBool(), Shaders::setFloat(), Shaders::setInt(), Shaders::setMat2(), Shaders::setMat3(), Shaders::setMat4(), Shaders::setUniform1iv() (+4 more)

### Community 20 - "Community 20"
Cohesion: 0.14
Nodes (15): JointType, BEVEL, MITER, ROUND, TermType, BUTT, CONNECT, ROUND (+7 more)

### Community 21 - "Community 21"
Cohesion: 0.13
Nodes (8): VAO, _ids, _setup_func, Texture::bind(), VAO::bind(), VAO::_create(), VAO::setup(), VAO::unbind()

### Community 22 - "Community 22"
Cohesion: 0.12
Nodes (5): Input, _last_pressed, _old_count, processInputs(), Window::_poll()

### Community 23 - "Community 23"
Cohesion: 0.17
Nodes (16): Noise::create(), Noise::regenerate(), Noise::setCellularDistanceIndex0(), Noise::setCellularDistanceIndex1(), Noise::setCellularGridJitter(), Noise::setCellularSizeJitter(), Noise::setCellularValueIndex(), Noise::setDimensions() (+8 more)

### Community 24 - "Community 24"
Cohesion: 0.12
Nodes (11): Duration, getDurationSeconds(), LectureMode, Loop, Once, PingPong, Reverse, setDuration() (+3 more)

### Community 25 - "Community 25"
Cohesion: 0.15
Nodes (11): IBO, id, VBO, id, needs_edit, IBO::bind(), IBO::edit(), VBO::bind() (+3 more)

### Community 26 - "Community 26"
Cohesion: 0.12
Nodes (10): UIRenderer::addPlane(), UIRenderer::push(), UIRenderer::pushWorld(), UIRenderer::removePlane(), UIRenderer::_renderPlanes(), UIRenderer::_renderPlaneSDF(), UIRenderer::_renderSDFShapes(), UIRenderer::_renderWorldSDFShapes() (+2 more)

### Community 27 - "Community 27"
Cohesion: 0.12
Nodes (14): Node_RadioButton::build(), Node_Slider::~Node_Slider(), Node_Text::clear(), Node_Text::getAnchorPosition(), Node_Text::_register(), Node_Text::setAnchorMode(), Node_Text::setMaxStrSize(), Node_Text::setWrappingMin() (+6 more)

### Community 28 - "Community 28"
Cohesion: 0.18
Nodes (9): getDuration(), TransformAnimator, positionTrack, rotationTrack, scaleTrack, Transform, position, rotation (+1 more)

### Community 29 - "Community 29"
Cohesion: 0.13
Nodes (6): operator<<(), SDF_ColorModes, COLORMAP, GRADIENT, GRAYSCALE, GUI_Layout()

### Community 30 - "Community 30"
Cohesion: 0.14
Nodes (8): Texture, _depth, _height, id, _target, _width, Texture::parameteri(), Texture::setTarget()

### Community 31 - "Community 31"
Cohesion: 0.14
Nodes (5): Material, _shader, state, _texSlots, _uniforms

### Community 32 - "Community 32"
Cohesion: 0.26
Nodes (12): Mesh_info, aa_btm, aa_top, btm, top, Polyline::bevel_joint(), Polyline::butt_ending(), Polyline::connect_ending() (+4 more)

### Community 33 - "Community 33"
Cohesion: 0.13
Nodes (8): Node::Node(), Node::pop_child(), Node::push(), Node::_register(), SceneGraph::emplace(), SceneGraph::init(), SceneGraph::operator[](), SceneGraph::SceneGraph()

### Community 34 - "Community 34"
Cohesion: 0.15
Nodes (7): Node_RadioButton, _active, _radius, _type, Node_RadioButton::Node_RadioButton(), Node_RadioButton::observeRadio(), Node_RadioButton::_register()

### Community 35 - "Community 35"
Cohesion: 0.20
Nodes (3): operator<<(), Window, Node_UI

### Community 36 - "Community 36"
Cohesion: 0.23
Nodes (4): setSpeed(), Timeline, tracks, Track()

### Community 37 - "Community 37"
Cohesion: 0.16
Nodes (7): getNormalizedTime(), class(), ShakeGenerator::shake2D(), ShakeGenerator::shake3D(), close_callback(), key_callback(), scroll_callback()

### Community 38 - "Community 38"
Cohesion: 0.22
Nodes (10): Camera::_computeProjection(), Camera::_computeVP(), Camera::_correctZoom(), Camera::setFOV(), Camera::setRange(), Camera::setZFar(), Camera::setZNear(), Camera::setZoom() (+2 more)

### Community 39 - "Community 39"
Cohesion: 0.22
Nodes (8): attachShader(), compileShader(), freeShader(), loadShaders(), Shaders::create(), Shaders::loadFromStrings(), Shaders::reload(), Shaders::watch()

### Community 40 - "Community 40"
Cohesion: 0.13
Nodes (10): AsyncScreenshot, CreateArgs, fullscreen, h, hidden, iconified, maximized, monitor_id (+2 more)

### Community 41 - "Community 41"
Cohesion: 0.14
Nodes (6): Node_Block, anchorMode, _pos, rotation, _size, _type

### Community 42 - "Community 42"
Cohesion: 0.14
Nodes (6): PlaneRenderer::addPlane(), PlaneRenderer::_findNearestModel(), PlaneRenderer::removePlane(), PlaneRenderer::_renderPart(), PlaneRenderer::_subjectUpdate(), PlaneRenderer::_updateVBO()

### Community 43 - "Community 43"
Cohesion: 0.18
Nodes (3): Materials, life_state, loading

### Community 44 - "Community 44"
Cohesion: 0.15
Nodes (8): _texture_size_callback, operator<=>(), PlaneBase::getAllTransformations(), PlaneBase::_hoverTriangle(), PlaneBase::_register(), PlaneBase::setAlpha(), PlaneBase::_setTextureOffset(), PlaneBase::_updateTexScaling()

### Community 45 - "Community 45"
Cohesion: 0.20
Nodes (6): Camera, ModelBase, _ModelData, camera, model, Window::placeHoveredTextAreaCursor()

### Community 46 - "Community 46"
Cohesion: 0.19
Nodes (5): getCurrentTime(), PropertyAnimator, callback, track, callback

### Community 47 - "Community 47"
Cohesion: 0.15
Nodes (8): RendererBase, Shaders, MainPtr, _max_glsl_tex_units, _monitors, _preset_shaders, _subs, Ptr

### Community 48 - "Community 48"
Cohesion: 0.19
Nodes (4): RendererBase, _is_active, _materials, _shaders

### Community 50 - "Community 50"
Cohesion: 0.17
Nodes (7): Material::bind(), Material::Material(), Material::set(), Material::setTexture(), Material::unbind(), Material::watch(), RenderState::update()

### Community 51 - "Community 51"
Cohesion: 0.17
Nodes (3): TextPlane, _offset, _parent

### Community 52 - "Community 52"
Cohesion: 0.18
Nodes (6): Node_CheckBox, _active, _radius, _type, Node_CheckBox::build(), Node_CheckBox::Node_CheckBox()

### Community 53 - "Community 53"
Cohesion: 0.18
Nodes (6): Node_Toggle, _active, _radius, _type, Node_Toggle::build(), Node_Toggle::Node_Toggle()

### Community 54 - "Community 54"
Cohesion: 0.18
Nodes (9): CellularDistanceFunc, Euclidean, EuclideanSq, Hybrid, Manhattan, MaxAxis, Noise::_generate(), Noise::setCellularDistanceFunc() (+1 more)

### Community 55 - "Community 55"
Cohesion: 0.20
Nodes (7): Frame, delay, pixels, Vector, h, total_time, w

### Community 56 - "Community 56"
Cohesion: 0.18
Nodes (3): Window::AsyncScreenshot::_asyncFunction(), Window::_updateHoveredModel(), Window::_updateHoveredModelIfNeeded()

### Community 57 - "Community 57"
Cohesion: 0.18
Nodes (9): RenderState, blend, blendDst, blendSrc, cullFace, depthclear, depthFunc, depthTest (+1 more)

### Community 58 - "Community 58"
Cohesion: 0.18
Nodes (4): _texture_callback, PlaneBase::setTexture(), PlaneBase::_subjectUpdate(), PlaneBase::_updateTextureOffset()

### Community 59 - "Community 59"
Cohesion: 0.18
Nodes (3): class(), Node_MouseInput::Node_MouseInput(), Node_MouseInput::_subjectUpdate()

### Community 61 - "Community 61"
Cohesion: 0.20
Nodes (8): CellularReturnType, Index0, Index0Add1, Index0Div1, Index0Mul1, Index0Sub1, Noise::setCellularReturnType(), toFNReturnType()

### Community 62 - "Community 62"
Cohesion: 0.33
Nodes (7): Camera::Camera(), Camera::move(), Camera::rotate(), Camera::setPosition(), Camera::setRotation(), limitAngles(), yaw_pitch()

### Community 63 - "Community 63"
Cohesion: 0.22
Nodes (6): LineRenderer, camera, _ibo, _vao, _vbo, LineRenderer::render()

### Community 65 - "Community 65"
Cohesion: 0.22
Nodes (8): Type, CellularDistance, CellularValue, OpenSimplex2, OpenSimplex2S, Perlin, Value, White

### Community 66 - "Community 66"
Cohesion: 0.39
Nodes (4): Node_CheckBox::_subjectUpdate(), Node_RadioButton::_subjectUpdate(), Node_Slider::_subjectUpdate(), Node_Toggle::_subjectUpdate()

### Community 67 - "Community 67"
Cohesion: 0.25
Nodes (3): LineRenderer::gen_batch(), LineRenderer::LineRenderer(), UIRenderer::UIRenderer()

### Community 71 - "Community 71"
Cohesion: 0.32
Nodes (3): Window::addRenderer(), Window::getPresetShaders(), Window::removeRenderer()

### Community 72 - "Community 72"
Cohesion: 0.39
Nodes (4): Node_Block::center(), Node_Block::checkCollision2D(), Node_Block::getAnchorOffset(), Node_Block::getPosition()

### Community 73 - "Community 73"
Cohesion: 0.32
Nodes (3): Node_Text::Node_Text(), Node_Text::setText(), Node_UI::setColor()

### Community 74 - "Community 74"
Cohesion: 0.29
Nodes (6): Projection, Ortho, OrthoFixed, Perspective, UI, Camera::setProjectionType()

### Community 76 - "Community 76"
Cohesion: 0.29
Nodes (5): UVMode, Cartesian, Polar, Texture::setRepeat(), Texture::setUVMode()

### Community 78 - "Community 78"
Cohesion: 0.29
Nodes (5): Node_UI::setHorizontalOffset(), Node::detach_parent(), Node::to_string(), SceneGraph::at(), SceneGraph::to_string()

### Community 79 - "Community 79"
Cohesion: 0.29
Nodes (6): dependencies, description, homepage, license, name, version

### Community 80 - "Community 80"
Cohesion: 0.33
Nodes (3): Vertex, v_color, v_pos

### Community 81 - "Community 81"
Cohesion: 0.33
Nodes (4): Hitbox, Alpha, Full, None

### Community 83 - "Community 83"
Cohesion: 0.33
Nodes (5): FractalType, FBm, None, Ridged, Noise::setFractalType()

### Community 85 - "Community 85"
Cohesion: 0.33
Nodes (3): Node_Block::getGlobalTransform(), Node_Block::getLocalTransform(), Node_Text::update()

### Community 86 - "Community 86"
Cohesion: 0.33
Nodes (3): Polyline::define_aa_thickness(), Polyline::define_line_thickness(), Polyline::quad_index()

### Community 87 - "Community 87"
Cohesion: 0.47
Nodes (3): Window::char_callback(), Window::mouse_position_callback(), Window::window_iconify_callback()

### Community 88 - "Community 88"
Cohesion: 0.53
Nodes (4): _lineShadersData(), _planeSDFShadersData(), _planeShadersData(), _uiShapeShadersData()

### Community 89 - "Community 89"
Cohesion: 0.40
Nodes (4): Indices, _bc, _sc, _uc

### Community 90 - "Community 90"
Cohesion: 0.40
Nodes (4): DomainWarpType, Gradient, None, Noise::setDomainWarpType()

### Community 91 - "Community 91"
Cohesion: 0.40
Nodes (5): Preset, Line, Plane, PlaneSDF, UIShape

### Community 95 - "Community 95"
Cohesion: 0.50
Nodes (4): SDFMode, Mask, None, Shape

### Community 97 - "Community 97"
Cohesion: 0.50
Nodes (3): Type, Raw, Text

### Community 102 - "Community 102"
Cohesion: 0.67
Nodes (3): PositionMode, Absolute, Relative

## Knowledge Gaps
- **397 isolated node(s):** `GL`, `Once`, `Reverse`, `Loop`, `PingPong` (+392 more)
  These have ≤1 connection - possible missing edges. (Counts symbols only; 973 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **27 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `Window` connect `Community 0` to `Community 101`, `Community 71`, `Community 40`, `Community 9`, `Community 106`, `Community 45`, `Community 47`, `Community 92`, `Community 49`, `Community 22`, `Community 56`, `Community 60`?**
  _High betweenness centrality (0.181) - this node is a cross-community bridge._
- **What connects `GL`, `Once`, `Reverse` to the rest of the system?**
  _397 weakly-connected nodes found - possible missing edges._
- **Should `Community 0` be split into smaller, more focused modules?**
  _Cohesion score 0.015384615384615385 - nodes in this community are weakly interconnected._
- **Why does `Noise` connect `Community 1` to `Community 65`, `Community 43`, `Community 83`, `Community 54`, `Community 23`, `Community 90`, `Community 61`?**
  _High betweenness centrality (0.106) - this node is a cross-community bridge._
- **Should `Community 1` be split into smaller, more focused modules?**
  _Cohesion score 0.03636363636363636 - nodes in this community are weakly interconnected._
- **Why does `PlaneBase` connect `Community 3` to `Community 2`, `Community 99`, `Community 26`, `Community 5`, `Community 103`, `Community 42`, `Community 75`, `Community 43`, `Community 44`, `Community 16`, `Community 81`, `Community 58`, `Community 95`?**
  _High betweenness centrality (0.105) - this node is a cross-community bridge._
- **Should `Community 2` be split into smaller, more focused modules?**
  _Cohesion score 0.07215686274509804 - nodes in this community are weakly interconnected._