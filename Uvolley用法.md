```
    ///////////////////////////////////////////////////////////////////////////
    // net request
    ///////////////////////////////////////////////////////////////////////////

    private static final String TAG = "RegisterFragment";

    public static final String URL_BASE = "http://114.xx.10.xx:88/index.php?";
    public static final String URL_METHOD_CAPTCHA = "g=Api&m=User&a=Captcha";
    public static final String URL_METHOD_REGISTER = "g=Api&m=User&a=Register";

    private void register(final String mobile, final String password, final String captcha, final String name, final String mail, final String number) {
        final ProgressDialog pDialog = new ProgressDialog(mContext);
        pDialog.setMessage("Registering...");
        pDialog.show();

        Uvolley.init(mContext).post(new Uvolley.ICallBackForPost() {
            @Override
            public String getUrl() {
                return URL_BASE + URL_METHOD_REGISTER;
            }

            @Override
            public void doResponse(Uvolley.ResponseInfo info) {
                // 0.成功 4.手机号已注册 5.验证码错误 6.验证码已经过期
                switch (info.status){
                    case 0:
                        Utoast.toastOnMain(mContext, mContext.getString(R.string.user_register_register_successful));
                        mHandler.sendEmptyMessage(WHAT_CLEAR_TEXT);
                        break;
                    case 4:
                        Utoast.toastOnMain(mContext, mContext.getString(R.string.http_error_phone_registed));
                        break;
                    case 5:
                        Utoast.toastOnMain(mContext, mContext.getString(R.string.http_error_identify_code_wrong));
                        break;
                    case 6:
                        Utoast.toastOnMain(mContext, mContext.getString(R.string.http_error_identify_code_overdue));
                        break;
                }
                pDialog.hide();
            }

            @Override
            public void doError() {
                pDialog.hide();
                retryIt();
            }

            @Override
            public void assignParams(Map<String, String> params) {
                params.put("mobile", mobile);
                params.put("password", password);
                params.put("captcha", captcha);
                params.put("name", name);
                params.put("mail", mail);
                params.put("number", number);
                Log.i(TAG, "getParams: ==========2>" + params);
            }
        });
    }

    private void clearText() {
        mEtRegisterPw.setText("");
        mEtRegisterCaptcha.setText("");
        mEtRegisterPhone.setText("");
    }

    private void getCaptcha(final String phoneNumber) {
        Uvolley.init(mContext).get(new Uvolley.ICallBackForGet() {
            @Override
            public String getUrl() {
                return URL_BASE + URL_METHOD_CAPTCHA + "&mobile=" + phoneNumber + "&captcha_type=1";
            }

            @Override
            public void doResponse(Uvolley.ResponseInfo info) {
                //0.成功 4.手机号已注册 7.手机号未注册 10.获取验证码失败
                switch (info.status){
                    case 0:
                        Utoast.toastOnMain(mContext, mContext.getString(R.string.user_register_sended));
                        Uview.enable(false, true, mTvRegisterGetAuthCode);
                        // 倒计时
                        mRemainTime = 60;
                        mHandler.postDelayed(mUpdateSecondRunnable, 1000);
                        break;
                    case 10:
                        Utoast.toastOnMain(mContext, mContext.getString(R.string.user_register_get_captcha_failed));
                        break;
                    case 4:
                        Utoast.toastOnMain(mContext, mContext.getString(R.string.user_register_has_registed));
                        break;
                }
            }

            @Override
            public void doError() {
                retryIt();
            }
        });
    }


    private void retryIt() {
        Utoast.toastOnMain(mContext, mContext.getString(R.string.retry));
    }
```