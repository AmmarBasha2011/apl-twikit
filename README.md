# مكتبة twikit للغة APL

مكتبة twikit للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `twikit`.

## التثبيت

```
عمار مكتبة تحميل twikit
```

أو من داخل مشروعك:

```apl
استورد twikit
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `twikit`، فلازم تكون متسطبة:

```
pip install twikit
```

## الكلمات اللي بتضيفها

**220 عنصراً عربياً** (الدوال: 199، الثوابت: 21).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `تويكيت_بوكمارك_بوكمارك_فولدير` | `twikit.bookmark.BookmarkFolder` | دالة |
| `تويكيت_بوكمارك_بوكمارك_فولدير_أضف` | `twikit.bookmark.BookmarkFolder.add` | دالة |
| `تويكيت_بوكمارك_بوكمارك_فولدير_احذف` | `twikit.bookmark.BookmarkFolder.delete` | دالة |
| `تويكيت_بوكمارك_بوكمارك_فولدير_جلب_تويتس` | `twikit.bookmark.BookmarkFolder.get_tweets` | دالة |
| `تويكيت_بوكمارك_بوكمارك_فولدير_يديت` | `twikit.bookmark.BookmarkFolder.edit` | دالة |
| `تويكيت_تريند_بلاك_تريند` | `twikit.trend.PlaceTrend` | دالة |
| `تويكيت_تريند_بلاك_تريندس` | `twikit.trend.PlaceTrends` | دالة |
| `تويكيت_تريند_تريند` | `twikit.trend.Trend` | دالة |
| `تويكيت_تريند_لوكاتيون` | `twikit.trend.Location` | دالة |
| `تويكيت_تريند_لوكاتيون_جلب_تريندس` | `twikit.trend.Location.get_trends` | دالة |
| `تويكيت_تويت_بول` | `twikit.tweet.Poll` | دالة |
| `تويكيت_تويت_بول_فوت` | `twikit.tweet.Poll.vote` | دالة |
| `تويكيت_تويت_تويت` | `twikit.tweet.Tweet` | دالة |
| `تويكيت_تويت_تويت_احذف` | `twikit.tweet.Tweet.delete` | دالة |
| `تويكيت_تويت_تويت_احذف_بوكمارك` | `twikit.tweet.Tweet.delete_bookmark` | دالة |
| `تويكيت_تويت_تويت_احذف_ريتويت` | `twikit.tweet.Tweet.delete_retweet` | دالة |
| `تويكيت_تويت_تويت_بوكمارك` | `twikit.tweet.Tweet.bookmark` | دالة |
| `تويكيت_تويت_تويت_تومبستون` | `twikit.tweet.TweetTombstone` | دالة |
| `تويكيت_تويت_تويت_جلب_ريتويتيرس` | `twikit.tweet.Tweet.get_retweeters` | دالة |
| `تويكيت_تويت_تويت_جلب_سيميلار_تويتس` | `twikit.tweet.Tweet.get_similar_tweets` | دالة |
| `تويكيت_تويت_تويت_جلب_فافوريتيرس` | `twikit.tweet.Tweet.get_favoriters` | دالة |
| `تويكيت_تويت_تويت_حدّث` | `twikit.tweet.Tweet.update` | دالة |
| `تويكيت_تويت_تويت_ريبلي` | `twikit.tweet.Tweet.reply` | دالة |
| `تويكيت_تويت_تويت_ريتويت` | `twikit.tweet.Tweet.retweet` | دالة |
| `تويكيت_تويت_تويت_فافوريت` | `twikit.tweet.Tweet.favorite` | دالة |
| `تويكيت_تويت_تويت_فروم_بيانات` | `twikit.tweet.tweet_from_data` | دالة |
| `تويكيت_تويت_تويت_ونفافوريت` | `twikit.tweet.Tweet.unfavorite` | دالة |
| `تويكيت_تويت_ستشيدوليد_تويت` | `twikit.tweet.ScheduledTweet` | دالة |
| `تويكيت_تويت_ستشيدوليد_تويت_احذف` | `twikit.tweet.ScheduledTweet.delete` | دالة |
| `تويكيت_تويت_كومونيتي_نوت` | `twikit.tweet.CommunityNote` | دالة |
| `تويكيت_تويت_كومونيتي_نوت_حدّث` | `twikit.tweet.CommunityNote.update` | دالة |
| `تويكيت_جمّع_جمّع` | `twikit.group.Group` | دالة |
| `تويكيت_جمّع_جمّع_أضف_ميمبيرس` | `twikit.group.Group.add_members` | دالة |
| `تويكيت_جمّع_جمّع_تشانج_اسم` | `twikit.group.Group.change_name` | دالة |
| `تويكيت_جمّع_جمّع_جلب_هيستوري` | `twikit.group.Group.get_history` | دالة |
| `تويكيت_جمّع_جمّع_حدّث` | `twikit.group.Group.update` | دالة |
| `تويكيت_جمّع_جمّع_سيند_ميساج` | `twikit.group.Group.send_message` | دالة |
| `تويكيت_جمّع_جمّع_ميساج` | `twikit.group.GroupMessage` | دالة |
| `تويكيت_جمّع_جمّع_ميساج_أضف_ريكتيون` | `twikit.group.GroupMessage.add_reaction` | دالة |
| `تويكيت_جمّع_جمّع_ميساج_احذف_ريكتيون` | `twikit.group.GroupMessage.remove_reaction` | دالة |
| `تويكيت_جمّع_جمّع_ميساج_جمّع` | `twikit.group.GroupMessage.group` | دالة |
| `تويكيت_جمّع_جمّع_ميساج_ريبلي` | `twikit.group.GroupMessage.reply` | دالة |
| `تويكيت_جويست_تويت_تويت` | `twikit.guest.tweet.Tweet` | دالة |
| `تويكيت_جويست_تويت_تويت_حدّث` | `twikit.guest.tweet.Tweet.update` | دالة |
| `تويكيت_جويست_كلينت_تويت_فروم_بيانات` | `twikit.guest.client.tweet_from_data` | دالة |
| `تويكيت_جويست_كلينت_جويست_كلينت` | `twikit.guest.client.GuestClient` | دالة |
| `تويكيت_جويست_كلينت_جويست_كلينت_بوست` | `twikit.guest.client.GuestClient.post` | دالة |
| `تويكيت_جويست_كلينت_جويست_كلينت_جلب` | `twikit.guest.client.GuestClient.get` | دالة |
| `تويكيت_جويست_كلينت_جويست_كلينت_جلب_تويت_حسب_يد` | `twikit.guest.client.GuestClient.get_tweet_by_id` | دالة |
| `تويكيت_جويست_كلينت_جويست_كلينت_جلب_وسير_تويتس` | `twikit.guest.client.GuestClient.get_user_tweets` | دالة |
| `تويكيت_جويست_كلينت_جويست_كلينت_جلب_وسير_حسب_سكرين_اسم` | `twikit.guest.client.GuestClient.get_user_by_screen_name` | دالة |
| `تويكيت_جويست_كلينت_جويست_كلينت_جلب_وسير_حسب_يد` | `twikit.guest.client.GuestClient.get_user_by_id` | دالة |
| `تويكيت_جويست_كلينت_جويست_كلينت_جلب_وسير_هيغليغتس_تويتس` | `twikit.guest.client.GuestClient.get_user_highlights_tweets` | دالة |
| `تويكيت_جويست_كلينت_جويست_كلينت_ريكويست` | `twikit.guest.client.GuestClient.request` | دالة |
| `تويكيت_جويست_كلينت_جويست_كلينت_فعّل` | `twikit.guest.client.GuestClient.activate` | دالة |
| `تويكيت_جويست_وسير_وسير` | `twikit.guest.user.User` | دالة |
| `تويكيت_جويست_وسير_وسير_جلب_تويتس` | `twikit.guest.user.User.get_tweets` | دالة |
| `تويكيت_جويست_وسير_وسير_جلب_هيغليغتس_تويتس` | `twikit.guest.user.User.get_highlights_tweets` | دالة |
| `تويكيت_جويست_وسير_وسير_حدّث` | `twikit.guest.user.User.update` | دالة |
| `تويكيت_جيو_بلاك` | `twikit.geo.Place` | دالة |
| `تويكيت_جيو_بلاك_حدّث` | `twikit.geo.Place.update` | دالة |
| `تويكيت_ستريمينج_DM_تيبينج_يفينت` | `twikit.streaming.DMTypingEvent` | دالة |
| `تويكيت_ستريمينج_DM_حدّث_يفينت` | `twikit.streaming.DMUpdateEvent` | دالة |
| `تويكيت_ستريمينج_إعداد_يفينت` | `twikit.streaming.ConfigEvent` | دالة |
| `تويكيت_ستريمينج_بيلود` | `twikit.streaming.Payload` | دالة |
| `تويكيت_ستريمينج_توبيك` | `twikit.streaming.Topic` | دالة |
| `تويكيت_ستريمينج_توبيك_تويت_ينجاجيمينت` | `twikit.streaming.Topic.tweet_engagement` | دالة |
| `تويكيت_ستريمينج_توبيك_دم_تيبينج` | `twikit.streaming.Topic.dm_typing` | دالة |
| `تويكيت_ستريمينج_توبيك_دم_حدّث` | `twikit.streaming.Topic.dm_update` | دالة |
| `تويكيت_ستريمينج_تويت_ينجاجيمينت_يفينت` | `twikit.streaming.TweetEngagementEvent` | دالة |
| `تويكيت_ستريمينج_ستريمينج_سيسيون` | `twikit.streaming.StreamingSession` | دالة |
| `تويكيت_ستريمينج_ستريمينج_سيسيون_حدّث_سوبسكريبتيونس` | `twikit.streaming.StreamingSession.update_subscriptions` | دالة |
| `تويكيت_ستريمينج_ستريمينج_سيسيون_ريكونيكت` | `twikit.streaming.StreamingSession.reconnect` | دالة |
| `تويكيت_ستريمينج_سوبسكريبتيونس_يفينت` | `twikit.streaming.SubscriptionsEvent` | دالة |
| `تويكيت_قائمة_قائمة` | `twikit.list.List` | دالة |
| `تويكيت_قائمة_قائمة_أضف_ميمبير` | `twikit.list.List.add_member` | دالة |
| `تويكيت_قائمة_قائمة_احذف_بانير` | `twikit.list.List.delete_banner` | دالة |
| `تويكيت_قائمة_قائمة_احذف_ميمبير` | `twikit.list.List.remove_member` | دالة |
| `تويكيت_قائمة_قائمة_جلب_تويتس` | `twikit.list.List.get_tweets` | دالة |
| `تويكيت_قائمة_قائمة_جلب_سوبسكريبيرس` | `twikit.list.List.get_subscribers` | دالة |
| `تويكيت_قائمة_قائمة_جلب_ميمبيرس` | `twikit.list.List.get_members` | دالة |
| `تويكيت_قائمة_قائمة_حدّث` | `twikit.list.List.update` | دالة |
| `تويكيت_قائمة_قائمة_يديت` | `twikit.list.List.edit` | دالة |
| `تويكيت_قائمة_قائمة_يديت_بانير` | `twikit.list.List.edit_banner` | دالة |
| `تويكيت_كس_كلينت_ترانساكتيون_ترانساكتيون_كلينت_ترانساكتيون` | `twikit.x_client_transaction.transaction.ClientTransaction` | دالة |
| `تويكيت_كس_كلينت_ترانساكتيون_ترانساكتيون_كلينت_ترانساكتيون_انيمات` | `twikit.x_client_transaction.transaction.ClientTransaction.animate` | دالة |
| `تويكيت_كس_كلينت_ترانساكتيون_ترانساكتيون_كلينت_ترانساكتيون_جلب_2_د_اري` | `twikit.x_client_transaction.transaction.ClientTransaction.get_2d_array` | دالة |
| `تويكيت_كس_كلينت_ترانساكتيون_ترانساكتيون_كلينت_ترانساكتيون_جلب_انيماتيون_مفتاح` | `twikit.x_client_transaction.transaction.ClientTransaction.get_animation_key` | دالة |
| `تويكيت_كس_كلينت_ترانساكتيون_ترانساكتيون_كلينت_ترانساكتيون_جلب_فراميس` | `twikit.x_client_transaction.transaction.ClientTransaction.get_frames` | دالة |
| `تويكيت_كس_كلينت_ترانساكتيون_ترانساكتيون_كلينت_ترانساكتيون_جلب_مفتاح` | `twikit.x_client_transaction.transaction.ClientTransaction.get_key` | دالة |
| `تويكيت_كس_كلينت_ترانساكتيون_ترانساكتيون_كلينت_ترانساكتيون_جلب_مفتاح_بايتات` | `twikit.x_client_transaction.transaction.ClientTransaction.get_key_bytes` | دالة |
| `تويكيت_كس_كلينت_ترانساكتيون_ترانساكتيون_كلينت_ترانساكتيون_جلب_ينديسيس` | `twikit.x_client_transaction.transaction.ClientTransaction.get_indices` | دالة |
| `تويكيت_كس_كلينت_ترانساكتيون_ترانساكتيون_كلينت_ترانساكتيون_جينيرات_ترانساكتيون_يد` | `twikit.x_client_transaction.transaction.ClientTransaction.generate_transaction_id` | دالة |
| `تويكيت_كس_كلينت_ترانساكتيون_ترانساكتيون_كلينت_ترانساكتيون_سولف` | `twikit.x_client_transaction.transaction.ClientTransaction.solve` | دالة |
| `تويكيت_كس_كلينت_ترانساكتيون_ترانساكتيون_كلينت_ترانساكتيون_فاليدات_ريسبونس` | `twikit.x_client_transaction.transaction.ClientTransaction.validate_response` | دالة |
| `تويكيت_كس_كلينت_ترانساكتيون_ترانساكتيون_كلينت_ترانساكتيون_ينيت` | `twikit.x_client_transaction.transaction.ClientTransaction.init` | دالة |
| `تويكيت_كس_كلينت_ترانساكتيون_روتاتيون_كونفيرت_روتاتيون_إلى_ماتريكس` | `twikit.x_client_transaction.rotation.convertRotationToMatrix` | دالة |
| `تويكيت_كس_كلينت_ترانساكتيون_روتاتيون_كونفيرت_روتاتيون_إلى_ماتريكس_2` | `twikit.x_client_transaction.rotation.convert_rotation_to_matrix` | دالة |
| `تويكيت_كس_كلينت_ترانساكتيون_كوبيك_كورف_كوبيك` | `twikit.x_client_transaction.cubic_curve.Cubic` | دالة |
| `تويكيت_كس_كلينت_ترانساكتيون_كوبيك_كورف_كوبيك_جلب_قيمة` | `twikit.x_client_transaction.cubic_curve.Cubic.get_value` | دالة |
| `تويكيت_كس_كلينت_ترانساكتيون_كوبيك_كورف_كوبيك_كالكولات` | `twikit.x_client_transaction.cubic_curve.Cubic.calculate` | دالة |
| `تويكيت_كس_كلينت_ترانساكتيون_وتيلس_أساس_64_ديكود` | `twikit.x_client_transaction.utils.base64_decode` | دالة |
| `تويكيت_كس_كلينت_ترانساكتيون_وتيلس_أساس_64_ينكود` | `twikit.x_client_transaction.utils.base64_encode` | دالة |
| `تويكيت_كس_كلينت_ترانساكتيون_وتيلس_عشري_إلى_هيكس` | `twikit.x_client_transaction.utils.float_to_hex` | دالة |
| `تويكيت_كس_كلينت_ترانساكتيون_وتيلس_هاندل_كس_ميجراتيون` | `twikit.x_client_transaction.utils.handle_x_migration` | دالة |
| `تويكيت_كس_كلينت_ترانساكتيون_وتيلس_هل_ود` | `twikit.x_client_transaction.utils.is_odd` | دالة |
| `تويكيت_كس_كلينت_ترانساكتيون_ينتيربولات_ينتيربولات` | `twikit.x_client_transaction.interpolate.interpolate` | دالة |
| `تويكيت_كس_كلينت_ترانساكتيون_ينتيربولات_ينتيربولات_نوم` | `twikit.x_client_transaction.interpolate.interpolate_num` | دالة |
| `تويكيت_كومونيتي_كومونيتي` | `twikit.community.Community` | دالة |
| `تويكيت_كومونيتي_كومونيتي_اربط` | `twikit.community.Community.join` | دالة |
| `تويكيت_كومونيتي_كومونيتي_جلب_تويتس` | `twikit.community.Community.get_tweets` | دالة |
| `تويكيت_كومونيتي_كومونيتي_جلب_موديراتورس` | `twikit.community.Community.get_moderators` | دالة |
| `تويكيت_كومونيتي_كومونيتي_جلب_ميمبيرس` | `twikit.community.Community.get_members` | دالة |
| `تويكيت_كومونيتي_كومونيتي_حدّث` | `twikit.community.Community.update` | دالة |
| `تويكيت_كومونيتي_كومونيتي_رول` | `twikit.community.CommunityRule` | دالة |
| `تويكيت_كومونيتي_كومونيتي_ريكويست_إلى_اربط` | `twikit.community.Community.request_to_join` | دالة |
| `تويكيت_كومونيتي_كومونيتي_سيرتش_تويت` | `twikit.community.Community.search_tweet` | دالة |
| `تويكيت_كومونيتي_كومونيتي_كريتور` | `twikit.community.CommunityCreator` | دالة |
| `تويكيت_كومونيتي_كومونيتي_ليف` | `twikit.community.Community.leave` | دالة |
| `تويكيت_كومونيتي_كومونيتي_ميمبير` | `twikit.community.CommunityMember` | دالة |
| `تويكيت_ميديا_انيماتيد_جيف` | `twikit.media.AnimatedGif` | دالة |
| `تويكيت_ميديا_تدفق` | `twikit.media.Stream` | دالة |
| `تويكيت_ميديا_تدفق_جلب` | `twikit.media.Stream.get` | دالة |
| `تويكيت_ميديا_تدفق_دونلود` | `twikit.media.Stream.download` | دالة |
| `تويكيت_ميديا_فوتو` | `twikit.media.Photo` | دالة |
| `تويكيت_ميديا_فيديو` | `twikit.media.Video` | دالة |
| `تويكيت_ميديا_فيديو_جلب_سوبتيتليس` | `twikit.media.Video.get_subtitles` | دالة |
| `تويكيت_ميديا_ميديا` | `twikit.media.Media` | دالة |
| `تويكيت_ميديا_ميديا_جلب` | `twikit.media.Media.get` | دالة |
| `تويكيت_ميديا_ميديا_دونلود` | `twikit.media.Media.download` | دالة |
| `تويكيت_ميساج_ميساج` | `twikit.message.Message` | دالة |
| `تويكيت_ميساج_ميساج_أضف_ريكتيون` | `twikit.message.Message.add_reaction` | دالة |
| `تويكيت_ميساج_ميساج_احذف` | `twikit.message.Message.delete` | دالة |
| `تويكيت_ميساج_ميساج_احذف_ريكتيون` | `twikit.message.Message.remove_reaction` | دالة |
| `تويكيت_ميساج_ميساج_ريبلي` | `twikit.message.Message.reply` | دالة |
| `تويكيت_نوتيفيكاتيون_نوتيفيكاتيون` | `twikit.notification.Notification` | دالة |
| `تويكيت_وتيلس_ب_64_إلى_نص` | `twikit.utils.b64_to_str` | دالة |
| `تويكيت_وتيلس_بويلد_تويت_بيانات` | `twikit.utils.build_tweet_data` | دالة |
| `تويكيت_وتيلس_بويلد_كويري` | `twikit.utils.build_query` | دالة |
| `تويكيت_وتيلس_بويلد_وسير_بيانات` | `twikit.utils.build_user_data` | دالة |
| `تويكيت_وتيلس_تيميستامب_إلى_تاريخ_ووقت` | `twikit.utils.timestamp_to_datetime` | دالة |
| `تويكيت_وتيلس_جد_قاموس` | `twikit.utils.find_dict` | دالة |
| `تويكيت_وتيلس_جد_ينتري_حسب_نوع` | `twikit.utils.find_entry_by_type` | دالة |
| `تويكيت_وتيلس_جلب_كويري_يد` | `twikit.utils.get_query_id` | دالة |
| `تويكيت_وتيلس_سطّح_بارامس` | `twikit.utils.flatten_params` | دالة |
| `تويكيت_وتيلس_سيرتش_خيارات` | `twikit.utils.SearchOptions` | دالة |
| `تويكيت_وتيلس_فلو` | `twikit.utils.Flow` | دالة |
| `تويكيت_وتيلس_فلو_سو_ينيت` | `twikit.utils.Flow.sso_init` | دالة |
| `تويكيت_وتيلس_فلو_يكسيكوت_تاسك` | `twikit.utils.Flow.execute_task` | دالة |
| `تويكيت_وتيلس_نتيجة` | `twikit.utils.Result` | دالة |
| `تويكيت_وتيلس_نتيجة_التالي` | `twikit.utils.Result.next` | دالة |
| `تويكيت_وتيلس_نتيجة_بريفياوس` | `twikit.utils.Result.previous` | دالة |
| `تويكيت_وتيلس_نتيجة_يمبتي` | `twikit.utils.Result.empty` | دالة |
| `تويكيت_وتيلس_هتبكس_ترانسبورت_إلى_ورل` | `twikit.utils.httpx_transport_to_url` | دالة |
| `تويكيت_وسير_وسير` | `twikit.user.User` | دالة |
| `تويكيت_وسير_وسير_بلوك` | `twikit.user.User.block` | دالة |
| `تويكيت_وسير_وسير_جلب_تويتس` | `twikit.user.User.get_tweets` | دالة |
| `تويكيت_وسير_وسير_جلب_دم_هيستوري` | `twikit.user.User.get_dm_history` | دالة |
| `تويكيت_وسير_وسير_جلب_سوبسكريبتيونس` | `twikit.user.User.get_subscriptions` | دالة |
| `تويكيت_وسير_وسير_جلب_فولويرس` | `twikit.user.User.get_followers` | دالة |
| `تويكيت_وسير_وسير_جلب_فولويرس_ياو_كنو` | `twikit.user.User.get_followers_you_know` | دالة |
| `تويكيت_وسير_وسير_جلب_فولوينج` | `twikit.user.User.get_following` | دالة |
| `تويكيت_وسير_وسير_جلب_فيريفيد_فولويرس` | `twikit.user.User.get_verified_followers` | دالة |
| `تويكيت_وسير_وسير_جلب_لاتيست_فريندس` | `twikit.user.User.get_latest_friends` | دالة |
| `تويكيت_وسير_وسير_جلب_لاتيست_فولويرس` | `twikit.user.User.get_latest_followers` | دالة |
| `تويكيت_وسير_وسير_جلب_هيغليغتس_تويتس` | `twikit.user.User.get_highlights_tweets` | دالة |
| `تويكيت_وسير_وسير_حدّث` | `twikit.user.User.update` | دالة |
| `تويكيت_وسير_وسير_سيند_دم` | `twikit.user.User.send_dm` | دالة |
| `تويكيت_وسير_وسير_فولو` | `twikit.user.User.follow` | دالة |
| `تويكيت_وسير_وسير_موت` | `twikit.user.User.mute` | دالة |
| `تويكيت_وسير_وسير_ونبلوك` | `twikit.user.User.unblock` | دالة |
| `تويكيت_وسير_وسير_ونفولو` | `twikit.user.User.unfollow` | دالة |
| `تويكيت_وسير_وسير_ونموت` | `twikit.user.User.unmute` | دالة |
| `تويكيت_وي_ميتريكس_دوم_موك_دوكومينت` | `twikit.ui_metrics.dom.MockDocument` | دالة |
| `تويكيت_وي_ميتريكس_دوم_موك_دوكومينت_إنشاء_يليمينت` | `twikit.ui_metrics.dom.MockDocument.createElement` | دالة |
| `تويكيت_وي_ميتريكس_دوم_موك_دوكومينت_جلب_يليمينتس_حسب_تاج_اسم` | `twikit.ui_metrics.dom.MockDocument.getElementsByTagName` | دالة |
| `تويكيت_وي_ميتريكس_دوم_موك_يليمينت` | `twikit.ui_metrics.dom.MockElement` | دالة |
| `تويكيت_وي_ميتريكس_دوم_موك_يليمينت_ألحق_تشيلد` | `twikit.ui_metrics.dom.MockElement.appendChild` | دالة |
| `تويكيت_وي_ميتريكس_دوم_موك_يليمينت_احذف` | `twikit.ui_metrics.dom.MockElement.remove` | دالة |
| `تويكيت_وي_ميتريكس_دوم_موك_يليمينت_احذف_تشيلد` | `twikit.ui_metrics.dom.MockElement.removeChild` | دالة |
| `تويكيت_وي_ميتريكس_دوم_موك_يليمينت_ضبط_اتريبوت` | `twikit.ui_metrics.dom.MockElement.setAttribute` | دالة |
| `تويكيت_وي_ميتريكس_سولف_وي_ميتريكس` | `twikit.ui_metrics.solve_ui_metrics` | دالة |
| `تويكيت_يرورس_اكاونت_سوسبينديد` | `twikit.errors.AccountSuspended` | دالة |
| `تويكيت_يرورس_اكاونت_لوكيد` | `twikit.errors.AccountLocked` | دالة |
| `تويكيت_يرورس_باد_ريكويست` | `twikit.errors.BadRequest` | دالة |
| `تويكيت_يرورس_تو_كثير_ريكويستس` | `twikit.errors.TooManyRequests` | دالة |
| `تويكيت_يرورس_تويت_نوت_افيلابل` | `twikit.errors.TweetNotAvailable` | دالة |
| `تويكيت_يرورس_تويتير_استثناء` | `twikit.errors.TwitterException` | دالة |
| `تويكيت_يرورس_دوبليكات_تويت` | `twikit.errors.DuplicateTweet` | دالة |
| `تويكيت_يرورس_ريس_يكسيبتيونس_فروم_ريسبونس` | `twikit.errors.raise_exceptions_from_response` | دالة |
| `تويكيت_يرورس_ريكويست_مهلة` | `twikit.errors.RequestTimeout` | دالة |
| `تويكيت_يرورس_سيرفير_خطأ` | `twikit.errors.ServerError` | دالة |
| `تويكيت_يرورس_فوربيدين` | `twikit.errors.Forbidden` | دالة |
| `تويكيت_يرورس_كاولد_نوت_تويت` | `twikit.errors.CouldNotTweet` | دالة |
| `تويكيت_يرورس_نوت_فاوند` | `twikit.errors.NotFound` | دالة |
| `تويكيت_يرورس_وسير_نوت_فاوند` | `twikit.errors.UserNotFound` | دالة |
| `تويكيت_يرورس_وسير_ونافيلابل` | `twikit.errors.UserUnavailable` | دالة |
| `تويكيت_يرورس_وناوثوريزيد` | `twikit.errors.Unauthorized` | دالة |
| `تويكيت_يرورس_ينفاليد_ميديا` | `twikit.errors.InvalidMedia` | دالة |
| `تويكيت_بوكمارك_TYPE_تشيكينج` | `twikit.bookmark.TYPE_CHECKING` | ثابت |
| `تويكيت_تريند_TYPE_تشيكينج` | `twikit.trend.TYPE_CHECKING` | ثابت |
| `تويكيت_تويت_TYPE_تشيكينج` | `twikit.tweet.TYPE_CHECKING` | ثابت |
| `تويكيت_جمّع_TYPE_تشيكينج` | `twikit.group.TYPE_CHECKING` | ثابت |
| `تويكيت_جويست_تويت_TYPE_تشيكينج` | `twikit.guest.tweet.TYPE_CHECKING` | ثابت |
| `تويكيت_جويست_كلينت_TOKEN` | `twikit.guest.client.TOKEN` | ثابت |
| `تويكيت_جويست_كلينت_دومين` | `twikit.guest.client.DOMAIN` | ثابت |
| `تويكيت_جويست_وسير_TYPE_تشيكينج` | `twikit.guest.user.TYPE_CHECKING` | ثابت |
| `تويكيت_جيو_TYPE_تشيكينج` | `twikit.geo.TYPE_CHECKING` | ثابت |
| `تويكيت_ستريمينج_TYPE_تشيكينج` | `twikit.streaming.TYPE_CHECKING` | ثابت |
| `تويكيت_قائمة_TYPE_تشيكينج` | `twikit.list.TYPE_CHECKING` | ثابت |
| `تويكيت_كس_كلينت_ترانساكتيون_ترانساكتيون_كلينت_ترانساكتيون_اديتيونال_عشوائي_رقم` | `twikit.x_client_transaction.transaction.ClientTransaction.ADDITIONAL_RANDOM_NUMBER` | ثابت |
| `تويكيت_كس_كلينت_ترانساكتيون_ترانساكتيون_كلينت_ترانساكتيون_افتراضي_كيورد` | `twikit.x_client_transaction.transaction.ClientTransaction.DEFAULT_KEYWORD` | ثابت |
| `تويكيت_كومونيتي_TYPE_تشيكينج` | `twikit.community.TYPE_CHECKING` | ثابت |
| `تويكيت_كونستانتس_TOKEN` | `twikit.constants.TOKEN` | ثابت |
| `تويكيت_كونستانتس_دومين` | `twikit.constants.DOMAIN` | ثابت |
| `تويكيت_ميديا_TYPE_تشيكينج` | `twikit.media.TYPE_CHECKING` | ثابت |
| `تويكيت_ميساج_TYPE_تشيكينج` | `twikit.message.TYPE_CHECKING` | ثابت |
| `تويكيت_نوتيفيكاتيون_TYPE_تشيكينج` | `twikit.notification.TYPE_CHECKING` | ثابت |
| `تويكيت_وتيلس_TYPE_تشيكينج` | `twikit.utils.TYPE_CHECKING` | ثابت |
| `تويكيت_وسير_TYPE_تشيكينج` | `twikit.user.TYPE_CHECKING` | ثابت |
