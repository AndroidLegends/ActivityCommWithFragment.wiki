# Activity与Fragment之间的相互通讯，你更喜欢哪种？ 
## A. handle
## B. Broadcast
## C. EventBus
## D. interface

选择一种，并且说出为什么用这种，而且不用其他三种的原因。
--------------------------------------------------------------
如果没有答案，或者不确定选哪种好，那么下面的内容将给你来来一种99%完美解决Activity与Fragment通信的方案。

Android中activity与fragment的通讯相信大家用上面的4种方案都可以实现，但到底哪个更好呢

先让我们聊聊Fragment为什么出现，这对于我们解决Activity与Fragment的通信有帮助。一个新事物的产生总是为了解决旧事物存在的问题，Fragment是android3.0的产物，在android3.0之前解决手机、平板电脑的适配问题是很头疼的，对ActivityGroup有印象的朋友，应该能深深的体会到ActivityGroup包裹的多个Activity之间切换等一系列的性能问题。由此Fragment诞生了。个人总结的Fragment的使命：

解决手机、平板电脑等各种设备的适配问题
解决多个Activity之间切换性能问题
模块化，因为模块化导致复用的好处
## Fragment的使用
Fragment是可以被包裹在多个不同Activity内的，同时一个Activity内可以包裹多个Fragment，Activity就如一个大的容器，它可以管理多个Fragment。所有Activity与Fragment之间存在依赖关系。

## Activity与Fragment通信方案
上文提到Activity与Fragment之间是存在依赖关系的，因此它们之间必然会涉及到通信问题，解决通信问题必然会涉及到对象之间的引用。因为Fragment的出现有一个重要的使命就是：模块化，从而提高复用性。若达到此效果，Fragment必须做到高内聚，低耦合。

## handle方案
` public class MainActivity extends FragmentActivity{ 
      //申明一个Handler 
      public Handler mHandler = new Handler(){       
          @Override
           public void handleMessage(Message msg) { 
                super.handleMessage(msg);
                 ...相应的处理代码
           }
     }
     ...相应的处理代码
   } 

    public class MainFragment extends Fragment{ 
          //保存Activity传递的handler
           private Handler mHandler;
           @Override
           public void onAttach(Activity activity) { 
                super.onAttach(activity);
               //这个地方已经产生了耦合，若还有其他的activity，这个地方就得修改 
                if(activity instance MainActivity){ 
                      mHandler =  ((MainActivity)activity).mHandler; 
                }
           }
           ...相应的处理代码
     }`