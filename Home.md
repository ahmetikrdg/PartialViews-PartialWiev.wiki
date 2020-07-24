Bu derste viewde shared klasörü açarak tasarımı parçalayıp oraya gönderdik oradan dinamik içerikleri lisete sayfası gibi yerlere
 @await Html.PartialAsync("_noproduct") aracılığıyla gönderdik yani artık bunu heryerde kullanabilirim oop gibi düşün ürün yoku verir
 @await Html.PartialAsync("_product",product) @* dinamik olduğu için obje bejler bende product u veririm*@
                                @* Listeden gelen her product objesini _productcshtml e gönderiyoruz ve gönderdiğimiz obje product prodyccshtml tarafından karşılanıyor ve karşılanan bilgi içerinden modelname desc yazdırılır *@ ürün listesini verir
