 * EnumSetをつかってListの仕組みを改修
 * JSPの配置場所はActionと一緒にするか別にするかをまとめる。
 * remoteでの接続設定からアノテーションを外す。
 * Entity#getAtributeInfo()/getAttributeMap()をやめてBeanUtilsのPropertyDescriptorを使用する
 * ActionとServletRequest/ServletResponseを疎結合にしてテストしやすくする。

----
JSONとjspの区別をなくすには
LacoderResponse.setMessage(message)
LacoderResponse.setData(obj)
LacoderResponse.setForward(file)
としてJSONではsetFileを無視すればいけるけど、dataに複数のObject入れるにはmapにしないといけないし、そもそもDtoRequest/DtoResponseにしないとアンバランス。なので今の方式でいいかな。jsonの時はsetJon(data)、csvの時はsetCsv(data, charset);