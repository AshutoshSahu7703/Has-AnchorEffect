*{
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: 'Poppins', sans-serif;
}
html,body{
    height: 100%;
    width: 100%;
}
body{
  background-color: black;
  display: flex;
  justify-content: center;
  align-items: center;
  color: white;
  position-anchor: --hover-effect;
}
.box{
    padding: 15px 25px;
    cursor: pointer;;
    font-size: 20px;
    border-radius: 10px;
}
.box:hover {
    anchor-name: --hover-effect;
}
.anchor{
    position: absolute;
    top: anchor(top);
    left: anchor(left);
    right: anchor(right);
    bottom: anchor(bottom);
    position-anchor: --hover-effect;
    background-color: rgba(128, 128, 128, 0.806);
    transition: all 0.3s linear;
    pointer-events: none;
    border-radius: 10px;
}
