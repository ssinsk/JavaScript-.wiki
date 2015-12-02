`function extractHdImg(src_img){

for(var px of src_img.values()){

px.setRed(16*(px.getRed()%16));/* the modulus of the division is multiplied by 16 */

px.setGreen(16*(px.getGreen()%16));

px.setBlue(16*(px.getBlue()%16));

}

return src_img;

}`