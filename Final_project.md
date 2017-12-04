# Features
* สามารถบันทึกอาหารที่กินในแต่ละมื้อ
* สามารถเพิ่มหรือแก้ไขรายการอาหาร
* สามารถค้นหารายการอาหาร
* สามารถแสดงข้อมูลโภชนการในแต่ละวัน
* สามารถแชร์มื้ออาหารที่กิน

# Design
ออกแบบตามหลัก Material design โดยใช้สีเขียวเป็นหลัก

<img src="https://github.com/jabwrb/final_project_android/blob/master/wiki/home.png" width="320">
<img src="https://github.com/jabwrb/final_project_android/blob/master/wiki/my_food.png" width="320">
<img src="https://github.com/jabwrb/final_project_android/blob/master/wiki/create_food.png" width="320">
<img src="https://github.com/jabwrb/final_project_android/blob/master/wiki/add_to_diary.png" width="320">
<img src="https://github.com/jabwrb/final_project_android/blob/master/wiki/search.png" width="320">

# APIs
## USDA NDB API
```
https://api.nal.usda.gov/ndb/
```
### Search

**Request**
```
https://api.nal.usda.gov/ndb/search/?format=JSON&api_key=ktIgvwf5tYCjIL7sdYWiQ43In5R2o8CTUOK4LJIP&ds=Standard%20Reference&sort=r&max=50&q=egg

format: JSON
api_key: ktIgvwf5tYCjIL7sdYWiQ43In5R2o8CTUOK4LJIP
ds: Standard Reference
sort: r
max: 50
q: egg
```

**Response**
```
{
  "list": {
    "q": "egg",
    "sr": "28",
    "ds": "Standard Reference",
    "start": 0,
    "end": 50,
    "total": 101,
    "group": "",
    "sort": "r",
    "item": [
      {
        "offset": 0,
        "group": "Baked Products",
        "name": "Bagels, egg",
        "ndbno": "18003",
        "ds": "SR"
      },
      {
        "offset": 1,
        "group": "Baked Products",
        "name": "Bread, egg",
        "ndbno": "18027",
        "ds": "SR"
      },
      {
        "offset": 2,
        "group": "Dairy and Egg Products",
        "name": "Egg, whole, raw, fresh",
        "ndbno": "01123",
        "ds": "SR"
      },
      {
        "offset": 3,
        "group": "Dairy and Egg Products",
        "name": "Egg, white, raw, fresh",
        "ndbno": "01124",
        "ds": "SR"
      },
      {
        "offset": 4,
        "group": "Dairy and Egg Products",
        "name": "Egg, yolk, raw, fresh",
        "ndbno": "01125",
        "ds": "SR"
      },
      {
        "offset": 5,
        "group": "Dairy and Egg Products",
        "name": "Egg, whole, cooked, fried",
        "ndbno": "01128",
        "ds": "SR"
      },
      {
        "offset": 6,
        "group": "Dairy and Egg Products",
        "name": "Egg, whole, cooked, omelet",
        "ndbno": "01130",
        "ds": "SR"
      },
      {
        "offset": 7,
        "group": "Dairy and Egg Products",
        "name": "Egg, whole, cooked, poached",
        "ndbno": "01131",
        "ds": "SR"
      },
      {
        "offset": 8,
        "group": "Dairy and Egg Products",
        "name": "Egg, whole, cooked, scrambled",
        "ndbno": "01132",
        "ds": "SR"
      },
      {
        "offset": 9,
        "group": "Dairy and Egg Products",
        "name": "Egg, whole, dried",
        "ndbno": "01133",
        "ds": "SR"
      },
      {
        "offset": 10,
        "group": "Dairy and Egg Products",
        "name": "Egg, yolk, dried",
        "ndbno": "01137",
        "ds": "SR"
      },
      {
        "offset": 11,
        "group": "Dairy and Egg Products",
        "name": "Egg substitute, powder",
        "ndbno": "01144",
        "ds": "SR"
      },
      {
        "offset": 12,
        "group": "Dairy and Egg Products",
        "name": "Egg, white, dried",
        "ndbno": "01173",
        "ds": "SR"
      },
      {
        "offset": 13,
        "group": "Dairy and Egg Products",
        "name": "Egg Mix, USDA Commodity",
        "ndbno": "01210",
        "ds": "SR"
      },
      {
        "offset": 14,
        "group": "Dairy and Egg Products",
        "name": "Eggs, scrambled, frozen mixture",
        "ndbno": "43285",
        "ds": "SR"
      },
      {
        "offset": 15,
        "group": "Baked Products",
        "name": "Bread, egg, toasted",
        "ndbno": "18028",
        "ds": "SR"
      },
      {
        "offset": 16,
        "group": "Baked Products",
        "name": "Crackers, matzo, egg",
        "ndbno": "18218",
        "ds": "SR"
      },
      {
        "offset": 17,
        "group": "Baked Products",
        "name": "Rolls, dinner, egg",
        "ndbno": "18344",
        "ds": "SR"
      },
      {
        "offset": 18,
        "group": "Baked Products",
        "name": "Crackers, matzo, egg and onion",
        "ndbno": "18400",
        "ds": "SR"
      },
      {
        "offset": 19,
        "group": "Sweets",
        "name": "Egg custards, dry mix",
        "ndbno": "19169",
        "ds": "SR"
      },
      {
        "offset": 20,
        "group": "Cereal Grains and Pasta",
        "name": "Noodles, egg, dry, enriched",
        "ndbno": "20109",
        "ds": "SR"
      },
      {
        "offset": 21,
        "group": "Cereal Grains and Pasta",
        "name": "Noodles, egg, enriched, cooked",
        "ndbno": "20110",
        "ds": "SR"
      },
      {
        "offset": 22,
        "group": "Cereal Grains and Pasta",
        "name": "Noodles, egg, dry, unenriched",
        "ndbno": "20409",
        "ds": "SR"
      },
      {
        "offset": 23,
        "group": "Fast Foods",
        "name": "Fast foods, egg, scrambled",
        "ndbno": "21018",
        "ds": "SR"
      },
      {
        "offset": 24,
        "group": "Fast Foods",
        "name": "McDONALD'S, Egg McMUFFIN",
        "ndbno": "21357",
        "ds": "SR"
      },
      {
        "offset": 25,
        "group": "Meals, Entrees, and Side Dishes",
        "name": "Potato salad with egg",
        "ndbno": "22971",
        "ds": "SR"
      },
      {
        "offset": 26,
        "group": "Dairy and Egg Products",
        "name": "Egg, yolk, raw, frozen, pasteurized",
        "ndbno": "01126",
        "ds": "SR"
      },
      {
        "offset": 27,
        "group": "Dairy and Egg Products",
        "name": "Egg, whole, cooked, hard-boiled",
        "ndbno": "01129",
        "ds": "SR"
      },
      {
        "offset": 28,
        "group": "Dairy and Egg Products",
        "name": "Egg, duck, whole, fresh, raw",
        "ndbno": "01138",
        "ds": "SR"
      },
      {
        "offset": 29,
        "group": "Dairy and Egg Products",
        "name": "Egg, goose, whole, fresh, raw",
        "ndbno": "01139",
        "ds": "SR"
      },
      {
        "offset": 30,
        "group": "Dairy and Egg Products",
        "name": "Egg, quail, whole, fresh, raw",
        "ndbno": "01140",
        "ds": "SR"
      },
      {
        "offset": 31,
        "group": "Dairy and Egg Products",
        "name": "Egg, turkey, whole, fresh, raw",
        "ndbno": "01141",
        "ds": "SR"
      },
      {
        "offset": 32,
        "group": "Dairy and Egg Products",
        "name": "Egg, whole, raw, frozen, pasteurized",
        "ndbno": "01171",
        "ds": "SR"
      },
      {
        "offset": 33,
        "group": "Dairy and Egg Products",
        "name": "Egg, white, raw, frozen, pasteurized",
        "ndbno": "01172",
        "ds": "SR"
      },
      {
        "offset": 34,
        "group": "Baby Foods",
        "name": "Babyfood, cereal, with eggs, strained",
        "ndbno": "03199",
        "ds": "SR"
      },
      {
        "offset": 35,
        "group": "Soups, Sauces, and Gravies",
        "name": "Soup, egg drop, Chinese restaurant",
        "ndbno": "27000",
        "ds": "SR"
      },
      {
        "offset": 36,
        "group": "Baked Products",
        "name": "Pie, egg custard, commercially prepared",
        "ndbno": "18317",
        "ds": "SR"
      },
      {
        "offset": 37,
        "group": "Cereal Grains and Pasta",
        "name": "Noodles, egg, spinach, enriched, dry",
        "ndbno": "20111",
        "ds": "SR"
      },
      {
        "offset": 38,
        "group": "Cereal Grains and Pasta",
        "name": "Noodles, egg, spinach, enriched, cooked",
        "ndbno": "20112",
        "ds": "SR"
      },
      {
        "offset": 39,
        "group": "Fast Foods",
        "name": "Fast foods, biscuit, with egg",
        "ndbno": "21002",
        "ds": "SR"
      },
      {
        "offset": 40,
        "group": "Fast Foods",
        "name": "McDONALD'S, Bacon, Egg & Cheese McGRIDDLES",
        "ndbno": "21327",
        "ds": "SR"
      },
      {
        "offset": 41,
        "group": "Fast Foods",
        "name": "McDONALD'S, Sausage, Egg & Cheese McGRIDDLES",
        "ndbno": "21329",
        "ds": "SR"
      },
      {
        "offset": 42,
        "group": "Fast Foods",
        "name": "McDONALD'S, Sausage McMUFFIN with Egg",
        "ndbno": "21359",
        "ds": "SR"
      },
      {
        "offset": 43,
        "group": "Fast Foods",
        "name": "McDONALD'S, Bacon Egg & Cheese Biscuit",
        "ndbno": "21360",
        "ds": "SR"
      },
      {
        "offset": 44,
        "group": "Fast Foods",
        "name": "McDONALD'S, Sausage Biscuit with Egg",
        "ndbno": "21362",
        "ds": "SR"
      },
      {
        "offset": 45,
        "group": "Meals, Entrees, and Side Dishes",
        "name": "Egg rolls, pork, refrigerated, heated",
        "ndbno": "22953",
        "ds": "SR"
      },
      {
        "offset": 46,
        "group": "Meals, Entrees, and Side Dishes",
        "name": "Egg rolls, chicken, refrigerated, heated",
        "ndbno": "22954",
        "ds": "SR"
      },
      {
        "offset": 47,
        "group": "Meals, Entrees, and Side Dishes",
        "name": "Egg rolls, vegetable, frozen, prepared",
        "ndbno": "22955",
        "ds": "SR"
      },
      {
        "offset": 48,
        "group": "Meals, Entrees, and Side Dishes",
        "name": "Sausage, egg and cheese breakfast biscuit",
        "ndbno": "32032",
        "ds": "SR"
      },
      {
        "offset": 49,
        "group": "American Indian/Alaska Native Foods",
        "name": "Fish, whitefish, eggs (Alaska Native)",
        "ndbno": "35158",
        "ds": "SR"
      }
    ]
  }
}
```

### Nutrient Report

**Request**
```
https://api.nal.usda.gov/ndb/nutrients/?format=JSON&api_key=ktIgvwf5tYCjIL7sdYWiQ43In5R2o8CTUOK4LJIP&nutrients=208&nutrients=204&nutrients=205&nutrients=203&nutrients=606&nutrients=601&nutrients=307&nutrients=291&nutrients=269&ndbno=01128

format: JSON
api_key: ktIgvwf5tYCjIL7sdYWiQ43In5R2o8CTUOK4LJIP
nutrients: 203, 204, 205, 208, 269, 291, 307, 601, 606
ndbno: 01128
```

**Response**
```
{
  "report": {
    "sr": "28",
    "groups": "All groups",
    "subset": "All foods",
    "end": 1,
    "start": 0,
    "total": 1,
    "foods": [
      {
        "ndbno": "01128",
        "name": "Egg, whole, cooked, fried",
        "weight": 46.0,
        "measure": "1.0 large",
        "nutrients": [
          {
            "nutrient_id": "203",
            "nutrient": "Protein",
            "unit": "g",
            "value": "6.26",
            "gm": 13.61
          },
          {
            "nutrient_id": "269",
            "nutrient": "Sugars, total",
            "unit": "g",
            "value": "0.18",
            "gm": 0.4
          },
          {
            "nutrient_id": "204",
            "nutrient": "Total lipid (fat)",
            "unit": "g",
            "value": "6.83",
            "gm": 14.84
          },
          {
            "nutrient_id": "205",
            "nutrient": "Carbohydrate, by difference",
            "unit": "g",
            "value": "0.38",
            "gm": 0.83
          },
          {
            "nutrient_id": "601",
            "nutrient": "Cholesterol",
            "unit": "mg",
            "value": "184",
            "gm": 401.0
          },
          {
            "nutrient_id": "208",
            "nutrient": "Energy",
            "unit": "kcal",
            "value": "90",
            "gm": 196.0
          },
          {
            "nutrient_id": "307",
            "nutrient": "Sodium, Na",
            "unit": "mg",
            "value": "95",
            "gm": 207.0
          },
          {
            "nutrient_id": "291",
            "nutrient": "Fiber, total dietary",
            "unit": "g",
            "value": "0.0",
            "gm": 0.0
          },
          {
            "nutrient_id": "606",
            "nutrient": "Fatty acids, total saturated",
            "unit": "g",
            "value": "1.989",
            "gm": 4.323
          }
        ]
      }
    ]
  }
}
```

# Presentation Video
https://youtu.be/976ckplomTY

# Download
<a href='https://play.google.com/store/apps/details?id=com.jabwrb.nutridiary&pcampaignid=MKT-Other-global-all-co-prtnr-py-PartBadge-Mar2515-1'><img alt='Get it on Google Play' src='https://play.google.com/intl/en_us/badges/images/generic/en_badge_web_generic.png' width="323"/></a>

APK: https://github.com/jabwrb/final_project_android/releases/download/v1.0/nutridiary-v1.0.apk

# Test summary
<img src="https://github.com/jabwrb/final_project_android/blob/master/wiki/coverage.png">