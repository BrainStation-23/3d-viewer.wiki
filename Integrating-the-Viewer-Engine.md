It's possible to embed the Online 3D Viewer Engine in your website to visualize 3D models.

# Basics

Get Start with index.html and create a div with id name bs_3D_viewer_root in body.

```js
<div id="bs_3D_viewer_root"></div>
```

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
```


Then you need a controller object named mainControllerValue which can help you to control every function’s value.

```js
<script>

        let mainControllerValue = {
            mainHeading: '3D viewer',
            assetLink: 'https://threejsfundamentals.org/threejs/resources/models/cartoon_lowpoly_small_city_free_pack/scene.gltf',
            controllerVisibility: true,
            rotation: 10,
            maxAngleForOrbit: 3.4,
            minAngleForOrbit: 0,
            zoomMax: 50,
            zoomMin: 10,
            defaultbg: 'green',
            bgColor: ['skyblue', "#D14250", "#8B9298", "#3888FD", "#198754", "#FFC107"],
            bgTexture: [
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

            htmlRotationtopLimitMin: 1.6,
            htmlRotationtopLimitMax: 3.2,
            htmlRotationBottonLimitMin: 0,
            htmlRotationBottonLimitMax: 1.6,
            htmlRotationLimitStep: 0.2,
            htmlRotationtopLimitDefaultValue: 3.1,
            htmlRotationBottonLimitDefaultValue: 0,

            htmlZoomInMin: -10,
            htmlZoomInMax: 10,
            htmlZoomOutMin: 50,
            htmlZoomOutMax: 90,
            zoomStape: 2,
            htmlZoomInDefaultValue: 10,
            htmlZoomOutDefaultValue: 50,
        }

</script>
```

Then you need to add the main script file. With the proper source. Like:
```js
<script type="module" src="https://cdn.jsdelivr.net/gh/moshiuzzaman/CDN@master/three.min.0.2.js"></script>
```

After adding this you can view 3D viewer in live server

## In Controller Object, Here:

| Prop name  | Description | Required | Default value | Example values |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| mainHeading  |  To set heading on the top  |  False | 3D Viewer | any thing |
| assetLink  | A link for the cloud 3D model.  |  True | https://threejsfundamentals.org/threejs/resources/models/cartoon_lowpoly_small_city_free_pack/scene.gltf |  https://threejsfundamentals.org/threejs/resources/models/cartoon_lowpoly_small_city_free_pack/scene.gltf |
| controllerVisibility  |  It is a Boolean attribute to visible functionalities or not.  |  False | true | false|
| rotation | This is the default value for auto rotation speed  |  True | 10 | 20 |
| maxAngleForOrbit  | Max Angle for Orbit rotation along the x axis  |  False | 3.4 | 2*3.4 |
| minAngleForOrbit  | Min Angle for Orbit rotation along the x axis  |  False | 0 | 0 |
| zoomMax  | Default Maximum zoom limit  |  false | 50 | 100 |
| zoomMin  | Default minimum zoom limit  |  false | 0 | -10 |
| defaultbg  | If there have no bgColor array then its show a default color  |  True | 'green' | 'black' |
| bgColor  | A list for the plane background color.  |  False | ['skyblue', "#D14250", "#8B9298", "#3888FD", "#198754", "#FFC107"] | ['black', "pink", "#8B9298", "#3888FD", "red", "#FFC107"] |
| bgTexture  | A list for the texture background color  |  False | [Object List](https://raw.githubusercontent.com/Siam456/FT_Filees/main/redmi%20image/obj%20array.txt) | [Object List](https://raw.githubusercontent.com/Siam456/FT_Filees/main/redmi%20image/obj%20array.txt) |
| htmlRotationSpeedMin  | Minimum rotation speed  |  False | -100 | -150 |
| htmlRotationSpeedMax  | Maximum rotation speed  |  False | 100 | 150 |
| htmlRotationSpeedStep  | In HTML input range we need to set steps. This is for Rotation speed input’s step  |  False | 5 | 10 |
| htmlRotationSpeedDefaultValue  | Rotation default value for html  |  False | 10 | 15 |
| htmlRotationtopLimitMin  | HTML range top limit Minimum value  |  False | 1.6 | 1.6 |
| htmlRotationtopLimitMax  | HTML range top limit Maximum value  |  False | 3.2 | 2*3.2 |
| htmlRotationBottonLimitMin  | HTML range Bottom limit Minimum value  |  False | 0 | 0 |
| htmlRotationBottonLimitMax  | HTML range Bottom limit Maximum value  |  False | 1.6 | 1.6 |
| htmlRotationLimitStep  | Steps for rotation range value  |  False | 0.2 | 0.4 |
| htmlRotationtopLimitDefaultValue  | Default value for top Limite  |  False | 3.1 | 2*3.2 |
| htmlRotationBottonLimitDefaultValue  | Default value for bottom Limite  |  False | 0 | 0 |
| htmlZoomInMin   | Minimum value for the zoom in range  |  False | -10 | -20 |
| htmlZoomInMax   | Maximum value for the zoom in range  |  False | 10 | 20 |
| htmlZoomOutMin | Minimum value for the zoom Out range  |  False | 50 | 40 |
| htmlZoomOutMax | Maximum value for the zoom Out range  |  False | 90 | 100 |
| zoomStape | Zoom In/Out range’s steps  |  False | 2 | 5 |
| htmlZoomInDefaultValue | Default value for the zoom In range  |  False | 10 | 0 |
| htmlZoomOutDefaultValue | Default value for the zoom Out range  |  False | 50 | 40 |




