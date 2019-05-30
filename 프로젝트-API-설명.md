# Run video call SDK PlayRTC
* PlayRTC SDK download([https://www.playrtc.com](https://www.playrtc.com)) 
* Use the bundle to run the playRTC class with the helper's token and name

```
new MaterialDialog.Builder(getActivity())
                                .title(R.string.app_name)
                                .titleColor(getResources().getColor(R.color.colorPrimary))
                                .content("도움을 요청하시겠습니까?")
                                .positiveText("확인")
                                .negativeText("취소")
                                .onPositive(new MaterialDialog.SingleButtonCallback() {
                                    @Override
                                    public void onClick(@NonNull MaterialDialog dialog, @NonNull DialogAction which) {
                                        //Use the bundle to run the playRTC class with the helper's token and name
                                        Bundle bundle = new Bundle();
                                        Intent intent = new Intent(getActivity(),PlayRTCMain.class);
                                        bundle.putString("token",pushToken);
                                        bundle.putString("name",nameText.getText().toString());
                                        intent.putExtras(bundle);
                                        startActivity(intent);
                                    }
                                })
                                .onNegative(new MaterialDialog.SingleButtonCallback() {
                                    @Override
                                    public void onClick(@NonNull MaterialDialog dialog, @NonNull DialogAction which) {
                                        dialog.dismiss();
                                    }
                                })
                                .show();
```

# Send FCM(Firebase Cloud Message)
* Implementation okHttp library in app level
* Setting the content of the notification to send
* Set body and header of request
* Create OkHttpClient class object to send a request
```
void sendFCM() {
        Gson gson = new Gson();
        NotificationModel notificationModel = new NotificationModel();
        notificationModel.to = destinationUserModel.pushToken;
        notificationModel.data.title = InitApp.sUser.getDisplayName() + " requested video call to you";
        notificationModel.data.text = playrtc.getChannelId();
        notificationModel.data.ip = getLocalIpAddress();
        RequestBody requestBody = RequestBody.create(MediaType.parse("application/json; charset=utf8"), gson.toJson(notificationModel));
        Request request = new Request.Builder()
                .header("Content-Type", "application/json")
                .addHeader("Authorization", "key=AIzaSyA3Bv1IEgeHVEGLajuQ0c7uaPe9ERPMMaI")
                .url("https://fcm.googleapis.com/fcm/send")
                .post(requestBody)
                .build();
        OkHttpClient okHttpClient = new OkHttpClient();
        okHttpClient.newCall(request).enqueue((new Callback() {
            @Override
            public void onFailure(Call call, IOException e) {

            }
            @Override
            public void onResponse(Call call, Response response) throws IOException {

            }
        }));
    }
```