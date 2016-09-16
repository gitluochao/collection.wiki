# 地理坐标点
 地理坐标点是指地球表面可以用经纬度描述的一个点。地理坐标点可以用来计算两个坐标位置间的距离

  {
    "mappings": {
      "restaurant": {
        "properties": {
          "name": {
            "type": "string"
          },
          "location": {
            "type": "geo_point"
          }
        }
      }
    }
  }
## 经纬度坐标格式
  PUT /attractions/restaurant/1
  {
    "name":     "Chipotle Mexican Grill",
    "location": "40.715, -74.011" <1>
  }

  PUT /attractions/restaurant/2
  {
    "name":     "Pala Pizza",
    "location": { <2>
      "lat":     40.722,
      "lon":    -73.989
    }
  }

  PUT /attractions/restaurant/3
  {
    "name":     "Mini Munchies Pizza",
    "location": [ -73.983, 40.719 ] <3>
  }


可能所有人都至少踩过一次这个坑：地理坐标点用字符串形式表示时是经度在前，维度在后（"latitude,longitude"），而数组形式表示时刚好相反，是纬度在前，经度在后（[longitude,latitude]）。


### 四种地理坐标点相关过滤方式
* geo_bounding_box::
  找出落在指定矩形框中的坐标点
* geo_distance::
  找出与指定位置在给定距离内的点
* geo_distance_range::
  找出与指定点距离在给定最小距离和最大距离之间的点
* geo_polygon::
  找出落在多边形中的点。这个过滤器使用代价很大。当你觉得自己需要使用它，最好先看看 geo-shapes
## 按距离聚合


