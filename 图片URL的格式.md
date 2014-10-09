通常一个图片是放在一个文件中的，但是游戏往往需要很多小图片，如果每个图片放在一个独立的文件中，就会需要很多次网络请求，从而影响游戏的加载速度。比如好的办法是放这些小图片放在一个图片文件中，只需一次网络请求就可以加载这些图片。所以Gamebuilder/画APP吧中的图片URL除了支持标准的URL外，还支持下面几种扩展的URL格式：

### 1.TexturePacker的JSON格式。

它由#分隔的两部分组成，前面部分是一个JSON URL，后面部分是图片的名称。JSON 文件是用TexturePacker产生的，里面描述了各个小图片的大小和位置。图片的名称用于获取指定小图的大小和位置。 如：

http://gamebuilder.duapp.com/cantk-game/assets/spritesheet/sample.json#image1.png

### 2.大图片URL+图片行数、列数和索引

它由#分隔的两部分组成，前面部分是一个大图片的URL，后面部分是大图片的行列数和小图索引值。如：

http://bcs.duapp.com/demogames/images/actions/1/a3.png#r2c5i0

其中r2c5i0表示大图是由2行5列的小图片组成，
