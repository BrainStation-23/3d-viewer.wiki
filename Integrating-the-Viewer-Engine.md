It's possible to embed the Online 3D Viewer Engine in your website to visualize 3D models.

# Basics

Get Start with index.html and create a div with id name  bs__root in body.

```js
<div id="bs__root"></div>
```js

# Embed with helper function

Then you have to create an importmap script with three.module.js cdn.

```js
<script type="importmap">
    {
        "imports": {
            "three": "https://cdn.jsdelivr.net/gh/Siam456/FT_Filees@main/files/three.module.js"
        }
    }
</script>
```js


Then you need a controller object named mainControllerValue which can help you to control every function’s value.

```js
<script>

        let mainControllerValue = {
            mainHaeding: '3D viewer',
            assetLink: 'https://threejsfundamentals.org/threejs/resources/models/cartoon_lowpoly_small_city_free_pack/scene.gltf',
            controllerVisibility: true,
            rotation: 10,
            maxAngleForOrbit: 3.4,
            minAngleForOrbit: 0,
            zoomMax: 50,
            zoomMin: 10,
            defaultbg: 'green',
            bgColor: ['skyblue', "#D14250", "#8B9298", "#3888FD", "#198754", "#FFC107"],
            bgTexrute: [
                {
                    texture_ft: "https://raw.githubusercontent.com/Siam456/FT_Filees/main/backgroundTexture/tropic_ft.jpg",
                    texture_bk: "https://raw.githubusercontent.com/Siam456/FT_Filees/main/backgroundTexture/tropic_bk.jpg",
                    texture_up: "https://raw.githubusercontent.com/Siam456/FT_Filees/main/backgroundTexture/tropic_up.jpg",
                    texture_dn: "https://raw.githubusercontent.com/Siam456/FT_Filees/main/backgroundTexture/tropic_dn.jpg",
                    texture_rt: "https://raw.githubusercontent.com/Siam456/FT_Filees/main/backgroundTexture/tropic_rt.jpg",
                    texture_lf: "https://raw.githubusercontent.com/Siam456/FT_Filees/main/backgroundTexture/tropic_lf.jpg"
                },
                {
                    texture_ft: "https://raw.githubusercontent.com/Siam456/FT_Filees/main/backgroundTexture/arid2_ft.jpg",
                    texture_bk: "https://raw.githubusercontent.com/Siam456/FT_Filees/main/backgroundTexture/arid2_bk.jpg",
                    texture_up: "https://raw.githubusercontent.com/Siam456/FT_Filees/main/backgroundTexture/arid2_up.jpg",
                    texture_dn: "https://raw.githubusercontent.com/Siam456/FT_Filees/main/backgroundTexture/arid2_dn.jpg",
                    texture_rt: "https://raw.githubusercontent.com/Siam456/FT_Filees/main/backgroundTexture/arid2_rt.jpg",
                    texture_lf: "https://raw.githubusercontent.com/Siam456/FT_Filees/main/backgroundTexture/arid2_lf.jpg"
                },
                {
                    texture_ft: "https://raw.githubusercontent.com/Siam456/FT_Filees/main/backgroundTexture/zeus_ft.jpg",
                    texture_bk: "https://raw.githubusercontent.com/Siam456/FT_Filees/main/backgroundTexture/zeus_bk.jpg",
                    texture_up: "https://raw.githubusercontent.com/Siam456/FT_Filees/main/backgroundTexture/zeus_up.jpg",
                    texture_dn: "https://raw.githubusercontent.com/Siam456/FT_Filees/main/backgroundTexture/zeus_dn.jpg",
                    texture_rt: "https://raw.githubusercontent.com/Siam456/FT_Filees/main/backgroundTexture/zeus_rt.jpg",
                    texture_lf: "https://raw.githubusercontent.com/Siam456/FT_Filees/main/backgroundTexture/zeus_lf.jpg"
                },
            ],
            htmlRotationSpeedMin: -100,
            htmlRotationSpeedMax: 100,
            htmlRotationSpeedStep: 5,
            htmlRotationSpeedDefaultValue: 10,

            htmlRotationtopLimiteMin: 1.6,
            htmlRotationtopLimiteMax: 3.2,
            htmlRotationBottonLimiteMin: 0,
            htmlRotationBottonLimiteMax: 1.6,
            htmlRotationLimiteStep: 0.2,
            htmlRotationtopLimiteDefaultValue: 3.1,
            htmlRotationBottonLimiteDefaultValue: 0,

            htmlZoomInMin: -10,
            htmlZoomInMax: 10,
            htmlZoomOutMin: 50,
            htmlZoomOutMax: 90,
            zoomStape: 2,
            htmlZoomInDefaultValue: 10,
            htmlZoomOutDefaultValue: 50,
        }

</script>
```js

Then you need to add the main script file. With the proper source. Like:
```js
<script type="module" src="https://cdn.jsdelivr.net/gh/moshiuzzaman/CDN@master/three.min.0.2.js"></script>
```js

After adding this you can view 3D viewer in live server

## In Controller Object, Here:

| Prop name  | Description | Default value | Example values |
| ------------- | ------------- | ------------- | ------------- |
| assetLink  | A link for the cloud 3D model.  | [Model Link](https://threejsfundamentals.org/threejs/resources/models/cartoon_lowpoly_small_city_free_pack/scene.gltf) |  [Model Link](https://threejsfundamentals.org/threejs/resources/models/cartoon_lowpoly_small_city_free_pack/scene.gltf) |
| controllerVisibility  |  It is a Boolean attribute to visible functionalities or not.  | true | false|
| Rotation | This is the default value for auto rotation speed  | 10 | 20 |
| maxAngleForOrbit  | Max Angle for Orbit rotation along the x axis  | 3.4 | 2*3.4 |
| minAngleForOrbit  | Min Angle for Orbit rotation along the x axis  | 0 | 0 |
| zoomMax  | Default Maximum zoom limit  | 50 | 100 |
| zoomMin  | Default minimum zoom limit  | 0 | -10 |
| defaultbg  | If there have no bgColor array then its show a default color  | 'green' | 'black' |
| bgColor  | A list for the plane background color.  | ['skyblue', "#D14250", "#8B9298", "#3888FD", "#198754", "#FFC107"] | ['black', "pink", "#8B9298", "#3888FD", "red", "#FFC107"] |
| bgTexrute  | A list for the texture background color  | [Object List](https://raw.githubusercontent.com/Siam456/FT_Filees/main/redmi%20image/obj%20array.txt) | [Object List](https://raw.githubusercontent.com/Siam456/FT_Filees/main/redmi%20image/obj%20array.txt) |
| htmlRotationSpeedMin  | Minimum rotation speed  | -100 | -150 |
| htmlRotationSpeedMax  | Maximum rotation speed  | 100 | 150 |
| htmlRotationSpeedStep  | In HTML input range we need to set steps. This is for Rotation speed input’s step  | 5 | 10 |
| htmlRotationSpeedDefaultValue  | Rotation default value for html  | 10 | 15 |
| htmlRotationtopLimiteMin  | HTML range top limit Minimum value  | 1.6 | 1.6 |
| htmlRotationtopLimiteMax  | HTML range top limit Maximum value  | 3.2 | 2*3.2 |
| htmlRotationBottonLimiteMin  | HTML range Bottom limit Minimum value  | 0 | 0 |
| htmlRotationBottonLimiteMax  | HTML range Bottom limit Maximum value  | 1.6 | 1.6 |
| htmlRotationLimiteStep  | Steps for rotation range value  | 0.2 | 0.4 |
| htmlRotationtopLimiteDefaultValue  | Default value for top Limite  | 3.1 | 2*3.2 |
| htmlRotationBottonLimiteDefaultValue  | Default value for bottom Limite  | 0 | 0 |
| htmlZoomInMin   | Minimum value for the zoom in range  | -10 | -20 |
| htmlZoomInMax   | Maximum value for the zoom in range  | 10 | 20 |
| htmlZoomOutMin | Minimum value for the zoom Out range  | 50 | 40 |
| htmlZoomOutMax | Maximum value for the zoom Out range  | 90 | 100 |
| zoomStape | Zoom In/Out range’s steps  | 2 | 5 |
| htmlZoomInDefaultValue | Default value for the zoom In range  | 10 | 0 |
| htmlZoomOutDefaultValue | Default value for the zoom Out range  | 50 | 40 |




