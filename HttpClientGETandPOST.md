[MobileMultiDownLoad](https://github.com/xiaojiang735962/MobileMultiDownLoad.wiki.git)Welcome to the HttpClientGETandPOST wiki!
###This is HttpClient Framework GET and POST request
* May be you can reference it
* This example is very easy
###Code:

        HttpClient hc = new DefaultHttpClient();
	    HttpGet hg = new HttpGet(path);
	    //使用客户端对象,把get请求对象发送出去
	    HttpResponse hr = hc.execute(hg);
	    //拿到相应头中的状态行
	    StatusLine sl = hr.getStatusLine();
	    //判断相应码是否为200
	    if(sl.getStatusCode() == 200){
	        //拿到相应头实体
	        HttpEntity he = hr.getEntity();
	        //拿到实体中的内容，即服务器返回的输入流
	        InputStream is = he.getContent();
	        String text = Utils.getTextFromStream(is);
	        System.out.println(text+"hhhh");
	        //发送消息让主线程刷新ＵＩ
	        Message msg = handler.obtainMessage();
	        msg.obj = text;
	        handler.sendMessage(msg);
        }
###MobileMultiDownload