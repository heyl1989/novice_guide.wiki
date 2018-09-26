    `
    private GuidDialog guidDialog1;
    private GuidDialog guidDialog2;
    private GuidDialog guidDialog3;

    private void showGuidOne() {

        guidDialog1.showDialog(R.layout.layout_guid_one);
        ImageView targetView1 = (ImageView) guidDialog1.findViewById(R.id.img_target_view);
        LinearLayout.LayoutParams lp = new LinearLayout.LayoutParams(targetView1.getLayoutParams());
        lp.setMargins(0, homeFragment.llKnowledgeNew.getTop(), 0, 0);
        targetView1.setLayoutParams(lp);
        ImageView imgbtn = (ImageView) guidDialog1.findViewById(R.id.img_know_btn);
        imgbtn.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                guidDialog1.dismiss();
                homeFragment.llCoin.post(new Runnable() {
                    @Override
                    public void run() {
                        showGuideTwo();
                    }
                });
            }
        });
    }

    private void showGuideTwo() {

        guidDialog2.showDialog(R.layout.layout_guid_two);
        ImageView targetView1 = (ImageView) guidDialog2.findViewById(R.id.img_target_view);
        if (homeFragment.isOnLine) {
            targetView1.setImageResource(R.drawable.img_guide_two_online);
        } else {
            targetView1.setImageResource(R.drawable.img_guide_two_offline);
        }
        LinearLayout.LayoutParams lp = new LinearLayout.LayoutParams(targetView1.getLayoutParams());
        lp.setMargins(0, homeFragment.llCoin.getTop(), 0, 0);
        targetView1.setLayoutParams(lp);
        ImageView imgbtn = (ImageView) guidDialog2.findViewById(R.id.img_order_btn);
        imgbtn.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                guidDialog2.dismiss();
            }
        });
    }

    public void showGuideThree() {
        if (null == guidDialog3) {
            guidDialog3 = new GuidDialog(mContext);
        }
        if (null == guidDialog2) {
            guidDialog2 = new GuidDialog(mContext);
        }
        if (null == guidDialog1) {
            guidDialog1 = new GuidDialog(mContext);
        }
        guidDialog3.showDialog(R.layout.layout_guid_three);
        ImageView targetView1 = (ImageView) guidDialog3.findViewById(R.id.img_order_target);
        if (homeFragment.isOnLine) {
            targetView1.setImageResource(R.drawable.img_on_order);
        } else {
            targetView1.setImageResource(R.drawable.img_off_order);
        }
        ImageView imgbtn = (ImageView) guidDialog3.findViewById(R.id.img_know_btn);
        imgbtn.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                guidDialog3.dismiss();
                homeFragment.llKnowledgeNew.post(new Runnable() {
                    @Override
                    public void run() {
                        showGuidOne();
                    }
                });
            }
        });
    }


public class GuidDialog extends Dialog {


    public GuidDialog(@NonNull Context context) {
        super(context, R.style.DialogBackgroundNull);
    }

    public void showDialog(int layoutResourse) {
        setContentView(layoutResourse);
        WindowManager.LayoutParams wl = getWindow().getAttributes();
        if(R.layout.layout_guid_three == layoutResourse){
            wl.gravity = Gravity.BOTTOM;
        }else{
            wl.gravity = Gravity.TOP;
        }
        getWindow().setAttributes(wl);
        setCanceledOnTouchOutside(false);
        setCancelable(false);
        show();
    }

}

`

```
 <style name="DialogBackgroundNull" parent="@android:style/Theme.Dialog">
        <item name="android:windowFrame">@null</item> <!--无边框-->
        <item name="android:windowIsFloating">true</item><!--悬浮在父界面之上-->
        <item name="android:windowIsTranslucent">true</item><!--允许呈现半透明状态-->
        <item name="android:windowNoTitle">true</item><!--无标题-->
        <item name="android:windowBackground">@color/transparent</item> <!--透明背景-->
        <item name="android:backgroundDimEnabled">true</item> <!-- 允许周围模糊 -->
        <item name="android:backgroundDimAmount">0.6</item><!--设置模糊灰度-->
    </style>
```