# Rose-camera
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Rose Selfie Camera 🌹</title>

<style>
body{
    margin:0;
    background:#111;
    color:white;
    font-family:Arial,sans-serif;
    display:flex;
    justify-content:center;
    align-items:center;
    height:100vh;
}

.container{
    position:relative;
    width:360px;
}

video,canvas{
    width:100%;
    border-radius:20px;
    border:5px solid white;
}

.overlay{
    position:absolute;
    top:0;
    left:0;
    width:100%;
    height:100%;
    pointer-events:none;
    display:flex;
    flex-wrap:wrap;
    justify-content:space-between;
    align-content:space-between;
    font-size:34px;
    padding:10px;
    box-sizing:border-box;
}

button{
    margin-top:15px;
    width:100%;
    padding:15px;
    border:none;
    border-radius:12px;
    font-size:18px;
    background:#ff2d55;
    color:white;
    cursor:pointer;
}

#capture{
    display:none;
}
</style>
</head>

<body>

<div class="container">

<video id="video" autoplay playsinline></video>

<div class="overlay">
🌹 🌹 🌹 🌹
🌹
🌹
🌹
🌹 🌹 🌹 🌹
</div>

<button id="open">Open Selfie Camera 🌹</button>
<button id="capture">Take Selfie 📸</button>

<canvas id="canvas" style="display:none;"></canvas>

</div>

<script>

const video=document.getElementById("video");
const open=document.getElementById("open");
const capture=document.getElementById("capture");
const canvas=document.getElementById("canvas");

open.onclick=async()=>{

try{

const stream=await navigator.mediaDevices.getUserMedia({
video:{
facingMode:"user"
}
});

video.srcObject=stream;

capture.style.display="block";
open.style.display="none";

}catch(e){
alert("Camera permission denied.");
}

};

capture.onclick=()=>{

canvas.width=video.videoWidth;
canvas.height=video.videoHeight;

const ctx=canvas.getContext("2d");

ctx.drawImage(video,0,0);

canvas.style.display="block";

const img=canvas.toDataURL("image/png");

const a=document.createElement("a");
a.href=img;
a.download="rose_selfie.png";
a.click();

};

</script>

</body>
</html>