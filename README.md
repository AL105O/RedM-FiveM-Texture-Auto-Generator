# RedM / FiveM Texture Auto Generator

**One source image. Multiple texture maps. Less time preparing textures and more time creating.**

Creating the perfect image for a custom model is only one part of the texturing process. Preparing the accompanying normal maps, material maps, masks and game-compatible DDS files can quickly become a repetitive, time-consuming task.

The Texture Auto Generator is a desktop utility developed by **Freak Icon** to simplify this stage of the RedM / RDR2 and FiveM asset-development workflow. It is designed to generate and prepare texture maps from an existing source image, so creators can spend less time switching between image editors and conversion utilities.

## What is it used for?

- Preparing texture sets for custom buildings, interiors, props and other game models.
- Generating additional material maps from a source image.
- Adjusting generated textures to suit the appearance of a particular material.
- Preparing consistently named files for use in game-model workflows.
- Converting texture images into DDS formats appropriate to the selected texture type.

The generator is a texture-preparation tool, not a replacement for a dedicated image editor or 3D modelling application. Start with artwork that you have created or have permission to use.

## Basic workflow

1. Create or select the source image (a PNG is the recommended starting point).
2. Load the image into the Texture Auto Generator.
3. Select or review the texture maps you need for your model and shader.
4. Adjust the available controls for each map and inspect the preview.
5. Check the source/output dimensions and applicable DDS compression settings.
6. Generate and export the selected textures.
7. Import the generated files into your Blender / Sollumz workflow and assign them to the correct shader texture slots.
8. Export or rebuild your game model using your usual tools and test its appearance in-game.

## Texture types and their purpose

Not every material requires every map. Choose the outputs appropriate to the shader used by your model.

| Texture suffix | Purpose |
| --- | --- |
| `_ab` | Base colour / albedo |
| `_abal`, `_al` | Alpha-bearing colour or related albedo textures, according to the shader |
| `_nm` | Normal map for surface detail |
| `_ma` | Packed material data; channel interpretation depends on the shader |
| `_mb` | Additional packed material data; channel interpretation depends on the shader |
| `_ao` | Ambient occlusion |
| `_rough` | Roughness |
| `_rma` | Packed roughness, metallic and occlusion data, where applicable |
| `_msk` | Mask data |
| `_pal` | Palette texture |
| `_c`, `__ctr`, `_d` | Special-purpose texture data according to the target shader |

The table documents texture naming conventions used in the generator's target workflow; consult the available map selections in your application build for the exact list of implemented outputs.

## DDS export and material compatibility

Game textures must be prepared with the correct dimensions, colour-space handling, channel packing and compression for the intended shader.

The following reference presets are from the RDR2 texture workflow used during development. They are not universal settings for every RDR2 or FiveM shader.

| Texture suffix | Reference DDS format |
| --- | --- |
| `_ab` | BC1 sRGB |
| `_abal`, `_al`, `_d` | BC3 sRGB |
| `_nm`, `_ma`, `_c`, `__ctr`, `_msk`, `_ao`, `_rma`, `_rough` | BC1 UNORM |
| `_mb` | BC3 UNORM |
| `_pal` | A8R8G8B8 sRGB (uncompressed reference layout) |

### Important texture-preparation notes

- Use power-of-two texture dimensions, such as 512 × 512, 1024 × 1024 or 2048 × 2048, where appropriate.
- Generate mipmaps when required by the game texture workflow.
- Use the colour-space setting required by the target shader. Data maps generally need linear rather than sRGB treatment, except where a particular game format requires otherwise.
- Alpha and packed material channels must match the target shader. Do not use a format that discards a required alpha channel.
- Inspect generated normal maps and material values in Blender and in-game. Image-derived maps are approximations and cannot recover exact physical surface properties from a colour image.
- Preserve your original image and review the exported DDS files before replacing an existing texture set.

## Suggested workflow tools

- An image editor like (paint.net) for preparing the original artwork.
- Blender with the appropriate Sollumz fork for model materials and shaders.
- CodeX or other native-resource tools where required by your game export workflow.
- RedM or FiveM for in-game testing.

## Distribution

Developed by **Freak Icon** for the game-modding community. The application is provided free of charge. Free distribution of the executable does not imply that the source code is open source or licensed for redistribution or modification.

## Credits

Thank you to the tool developers, technical contributors and creators who continue to share their knowledge with the RedM and FiveM modding communities.

## Feedback

If you discover an issue, please include the source-image format, requested output map, texture dimensions, selected export settings and a screenshot of the result where possible.

**Create the image. Generate the maps. Get back to building.**
