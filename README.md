# Ex08 Event Registration Web Application
## Date:11-12-2026

## AIM:
To design, develop and deploy a web application for event registration using Figma UI tool.

## UI DESIGN TOOL:
Figma

## DESIGN STEPS:

### Step 1:
Use frames to represent screens or sections.

### Step 2:
Add column grids for consistent spacing and alignment.

### Step 3:
Insert shapes, text, buttons, and icons.

### Step 4:
Use Auto Layout for flexible, responsive design.

### Step 5:
Define color, text, and effect styles globally for consistency.

### Step 6:
Name layers logically and group related elements.

### Step 6:
Link frames to show navigation or interactions.

### Step 7:
Select the specific frame while generating code using Anima plugin.

## CODE:
```
login page
index.html

    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="login-page" ><img class="logo" src="img/logo-1.png" />
<div class="rectangle" ></div>
<div class="text-wrapper" >LOGIN CREDENTIALS</div>
<div class="div" ></div>
<div class="rectangle-2" ></div>
<div class="text-wrapper-2" >USERNAME:</div>
<div class="text-wrapper-3" >PASSWORD:</div>
<div class="rectangle-3" ></div>
<div class="text-wrapper-4" >LOGIN</div></div>
</body>
</html>

style.css
.login-page {
  background-color: #ded2e1;
  width: 100%;
  min-width: 700px;
  min-height: 840px;
  position: relative;
}

.login-page .logo {
  position: absolute;
  top: 17px;
  left: 134px;
  width: 432px;
  height: 87px;
  aspect-ratio: 4.97;
  object-fit: cover;
}

.login-page .rectangle {
  position: absolute;
  top: 250px;
  left: 146px;
  width: 408px;
  height: 416px;
  background-color: #f5f5f5;
  border-radius: 25px;
}

.login-page .text-wrapper {
  position: absolute;
  top: 282px;
  left: 210px;
  width: 279px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 24px;
  text-align: center;
  letter-spacing: 0;
  line-height: normal;
}

.login-page .div {
  position: absolute;
  top: 399px;
  left: 198px;
  width: 308px;
  height: 59px;
  background-color: #d9d9d9;
}

.login-page .rectangle-2 {
  position: absolute;
  top: 520px;
  left: 198px;
  width: 308px;
  height: 62px;
  background-color: #d9d9d9;
}

.login-page .text-wrapper-2 {
  position: absolute;
  top: 360px;
  left: 205px;
  width: 147px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 24px;
  text-align: center;
  letter-spacing: 0;
  line-height: normal;
}

.login-page .text-wrapper-3 {
  position: absolute;
  top: 486px;
  left: 198px;
  width: 158px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 24px;
  text-align: center;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.login-page .rectangle-3 {
  position: absolute;
  top: 718px;
  left: 206px;
  width: 283px;
  height: 50px;
  background-color: #6bf1e6;
  border-radius: 20px;
}

.login-page .text-wrapper-4 {
  position: absolute;
  top: 716px;
  left: 208px;
  width: 281px;
  height: 52px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 24px;
  text-align: center;
  letter-spacing: 0;
  line-height: normal;
}


event page
index.html

    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="event-page" ><img class="sports" src="img/sports-1.png" />
<div class="rectangle" ></div>
<div class="text-wrapper" >SPORTS DAY EVENTS</div>
<div class="CRICKET-BADMINTON" >CRICKET<br/><br/>BADMINTON<br/><br/>RELAY<br/><br/>100 METERS<br/><br/>200 METERS<br/><br/>FOOTBALL<br/><br/>VOLLEY BALL</div></div>
</body>
</html>

style.css
.event-page {
  background-color: #ffffff;
  width: 100%;
  min-width: 700px;
  min-height: 840px;
  position: relative;
}

.event-page .sports {
  position: absolute;
  top: 0;
  left: 0;
  width: 700px;
  height: 840px;
  aspect-ratio: 1.5;
  object-fit: cover;
}

.event-page .rectangle {
  position: absolute;
  top: 62px;
  left: 265px;
  width: 375px;
  height: 517px;
  background-color: #d9d9d9;
}

.event-page .text-wrapper {
  position: absolute;
  top: 92px;
  left: 325px;
  width: 253px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 20px;
  text-align: center;
  letter-spacing: 0;
  line-height: normal;
}

.event-page .CRICKET-BADMINTON {
  position: absolute;
  top: 181px;
  left: 327px;
  width: 251px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 20px;
  letter-spacing: 0;
  line-height: normal;
}

registration page
index.html

    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="registration-page" ><img class="sports" src="img/sports-2.png" />
<div class="rectangle" ></div>
<div class="text-wrapper" >EVENT REGISTRATION</div>
<div class="div" ></div>
<div class="text-wrapper-2" >NAME:</div>
<div class="rectangle-2" ></div>
<div class="rectangle-3" ></div>
<div class="rectangle-4" ></div>
<div class="rectangle-5" ></div>
<div class="text-wrapper-3" >REGISTER NUMBER:</div>
<div class="text-wrapper-4" >DEPARTMENT:</div>
<div class="text-wrapper-5" >MOBILE NUMBER:</div>
<div class="rectangle-5" ></div>
<div class="text-wrapper-6" >EMAIL ID:</div></div>
</body>
</html>

```


## OUTPUT:
![alt text](<Screenshot 2026-12-10 183805.png>)
![alt text](<Screenshot 2026-12-10 183811.png>)
![alt text](<Screenshot 2026-12-10 183820.png>)

## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
