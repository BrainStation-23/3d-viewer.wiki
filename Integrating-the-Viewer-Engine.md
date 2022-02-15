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
            rotation: true,
            maxAngleForOrbit: 3.4,
            minAngleForOrbit: 0,
            zoom: true,
            zoomMax: 50,
            zoomMin: 10,
            defaultbg: 'skyblue',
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
            rotationSpeedMin: -100,
            rotationSpeedMax: 100,
            rotationSpeedStep: 5,
            rotationSpeedDefaultValue: 10,

            rotationtopLimitMin: 1.6,
            rotationtopLimitMax: 3.2,
            rotationBottonLimitMin: 0,
            rotationBottonLimitMax: 1.6,
            rotationLimitStep: 0.2,
            rotationtopLimitDefaultValue: 3.1,
            rotationBottonLimitDefaultValue: 0,

            zoomInMin: -10,
            zoomInMax: 10,
            zoomOutMin: 50,
            zoomOutMax: 90,
            zoomStape: 2,
            zoomInDefaultValue: 10,
            zoomOutDefaultValue: 50,
        }

</script>
```

Then you need to add the main script file. With the proper source. Like:
```js
<script type="module" src="https://cdn.jsdelivr.net/gh/moshiuzzaman/CDN@master/three.min.0.2.js"></script>
```

After adding this you can view 3D viewer in live server

## In Controller Object, Here:

<table>
<tr>
<th>property name</th>
<th>Description</th>
<th>Required </th>
<th> Default value</th>
<th> Example value</th>
</tr>
<tr>

<td>mainHeading</td>
<td>To set heading on the top</td>
<td> False </td>
<td>3D Viewer</td>
<td>Any Heading</td>
</tr>


<tr>
<td>assetLink </td>
<td>A link for the cloud 3D model</td>
<td>True </td>
<td>https://threejsfundamentals.org/
threejs/resources/models
/cartoon_lowpoly_small_city_free_pack/scene.gltf</td>
<td>.fbx, .obj, .gltf/.glf file link</td>
</tr>

<tr>
<td>controllerVisibility</td>
<td>It is a Boolean attribute to visible functionalities or not.</td>
<td> False</td>
<td>true</td>
<td>false</td>
</tr>

<tr>
<td>rotation</td>
<td>Enable/disable auto rotation</td>
<td> True</td>
<td>true</td>
<td>false</td>
</tr>

<tr>
<td>maxAngleForOrbit</td>
<td>Max Angle for Orbit rotation along the x axis</td>
<td> False</td>
<td>3.4</td>
<td>2*3.4</td>
</tr>

<tr>
<td>minAngleForOrbit</td>
<td>Min Angle for Orbit rotation along the x axis</td>
<td> False</td>
<td>0</td>
<td>0</td>
</tr>

<tr>
<td>zoom</td>
<td>Enable/disable Zoom</td>
<td> True</td>
<td>true</td>
<td>false</td>
</tr>

<tr>
<td>zoomMax</td>
<td>Default Maximum zoom limit</td>
<td> False</td>
<td>50</td>
<td>100</td>
</tr>

<tr>
<td>zoomMin</td>
<td>Default minimum zoom limit</td>
<td> False</td>
<td>0</td>
<td>-10</td>
</tr>

<tr>
<td>zoomMin</td>
<td>Default minimum zoom limit</td>
<td> False</td>
<td>0</td>
<td>-10</td>
</tr>

<tr>
<td>defaultbg</td>
<td>Default background color</td>
<td> True</td>
<td>'skyblue'</td>
<td>'red'</td>
</tr>

<tr>
<td>bgColor</td>
<td>A list for the plane background color.</td>
<td> False</td>
<td>['skyblue', "#D14250", "#8B9298", "#3888FD", "#198754", "#FFC107"]</td>
<td>['black', "pink", "#8B9298", "#3888FD", "red", "#FFC107"]</td>
</tr>

<tr>
<td>bgTexture</td>
<td>A list for the texture background color</td>
<td> False</td>
<td>Object List</td>
<td>Object List</td>
</tr>

<tr>
<td>rotationSpeedMin</td>
<td>Minimum rotation speed</td>
<td> False</td>
<td>-100</td>
<td>-150</td>
</tr>

<tr>
<td>rotationSpeedMax</td>
<td>Maximum rotation speed</td>
<td> False</td>
<td>100</td>
<td>150</td>
</tr>

<tr>
<td>rotationSpeedStep</td>
<td>In HTML input range we need to set steps. This is for Rotation speed input’s step</td>
<td> False</td>
<td>5</td>
<td>10</td>
</tr>

<tr>
<td>rotationSpeedDefaultValue</td>
<td>Rotation default value.</td>
<td> False</td>
<td>10</td>
<td>15</td>
</tr>

<tr>
<td>rotationtopLimitMin</td>
<td>HTML range top limit Maximum value</td>
<td> False</td>
<td>1.6</td>
<td>1.6</td>
</tr>

<tr>
<td>rotationtopLimitMax</td>
<td>HTML range top limit Maximum value</td>
<td> False</td>
<td>3.2</td>
<td>2*3.2</td>
</tr>

<tr>
<td>rotationBottonLimitMin</td>
<td>HTML range Bottom limit Minimum value</td>
<td> False</td>
<td>0</td>
<td>0</td>
</tr>

<tr>
<td>rotationBottonLimitMax</td>
<td>HTML range Bottom limit Maximum value</td>
<td> False</td>
<td>1.6</td>
<td>1.6</td>
</tr>

<tr>
<td>rotationLimitStep</td>
<td>Steps for rotation range value</td>
<td> False</td>
<td>0.2</td>
<td>0.4</td>
</tr>

<tr>
<td>rotationtopLimitDefaultValue</td>
<td>Default value for top Limite</td>
<td> False</td>
<td>3.1</td>
<td>2*3.2</td>
</tr>

<tr>
<td>rotationBottonLimitDefaultValue</td>
<td>Default value for bottom Limite</td>
<td> False</td>
<td>0</td>
<td>0</td>
</tr>

<tr>
<td>zoomInMin</td>
<td>Minimum value for the zoom in range</td>
<td> False</td>
<td>-10</td>
<td>-20</td>
</tr>

<tr>
<td>zoomInMax</td>
<td>Maximum value for the zoom in range</td>
<td> False</td>
<td>10</td>
<td>20</td>
</tr>

<tr>
<td>zoomOutMin</td>
<td>Minimum value for the zoom Out range</td>
<td> False</td>
<td>50</td>
<td>40</td>
</tr>

<tr>
<td>zoomOutMax</td>
<td>Maximum value for the zoom Out range</td>
<td> False</td>
<td>90</td>
<td>100</td>
</tr>

<tr>
<td>zoomOutMin</td>
<td>Minimum value for the zoom Out range</td>
<td> False</td>
<td>50</td>
<td>40</td>
</tr>

<tr>
<td>zoomStape</td>
<td>Zoom In/Out range’s steps</td>
<td> False</td>
<td>2</td>
<td>5</td>
</tr>

<tr>
<td>zoomInDefaultValue</td>
<td>Default value for the zoom In range</td>
<td> False</td>
<td>0</td>
<td>10</td>
</tr>

<tr>
<td>zoomOutDefaultValue</td>
<td>Default value for the zoom Out range</td>
<td> False</td>
<td>50</td>
<td>40</td>
</tr>

</table>




