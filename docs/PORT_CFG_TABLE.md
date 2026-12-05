| 配置键 | 字段 | 类型 | 默认值 | 非设置页引用数 | 主要生效文件 |
|---|---|---|---|---|---|
| `unreadBadgeOnBackButton` | unreadBadgeOnBackButton | Bool | false | 1 | org/telegram/ui/ActionBar/ActionBar.java |
| `useCustomEmoji` | useCustomEmoji | Bool | false | 0 |  |
| `repeatConfirm` | repeatConfirm | Bool | true | 1 | org/telegram/ui/ChatActivity.java |
| `DisableInstantCamera` | disableInstantCamera | Bool | true | 1 | org/telegram/ui/Components/ChatAttachAlertPhotoLayout.java |
| `showSeconds` | showSeconds | Bool | false | 1 | org/telegram/messenger/LocaleController.java |
| `IPv6` | useIPv6 | Bool | false | 2 | org/telegram/tgnet/ConnectionsManager.java, tw/nekomimi/nekogram/utils/DnsFactory.kt |
| `HidePhone` | hidePhone | Bool | true | 2 | org/telegram/ui/ProfileActivity.java, org/telegram/ui/SettingsActivity.java |
| `IgnoreBlocked` | ignoreBlocked | Bool | false | 9 | org/telegram/messenger/MessagesController.java, org/telegram/messenger/NotificationsController.java, org/telegram/ui/ChatActivity.java |
| `TabletMode` | tabletMode | Int | 0 | 1 | org/telegram/messenger/AndroidUtilities.java |
| `TypefaceUseDefault` | typeface | Bool | false | 32 | org/telegram/messenger/AndroidUtilities.java, org/telegram/messenger/RichMessageLayout.java, org/telegram/messenger/video/TextureRenderer.java |
| `HuanghunCustomTypeface` | huanghunCustomTypeface | Int | 0 | 2 | org/telegram/messenger/AndroidUtilities.java, tw/nekomimi/nekogram/helpers/TypefaceHelper.java |
| `HuanghunBubbleStyle` | huanghunBubbleStyle | Int | 0 | 7 | org/telegram/messenger/MessageCustomParamsHelper.java, org/telegram/messenger/MessageObject.java, org/telegram/messenger/SendMessagesHelper.java |
| `HuanghunBubbleFavorites` | huanghunBubbleFavorites | String | "" | 1 | tw/nekomimi/nekogram/helpers/HuanghunBubbleStyleHelper.java |
| `HuanghunBubbleRotation` | huanghunBubbleRotation | String | "" | 1 | tw/nekomimi/nekogram/helpers/HuanghunBubbleStyleHelper.java |
| `HuanghunBubbleRotationIndex` | huanghunBubbleRotationIndex | Int | 0 | 1 | tw/nekomimi/nekogram/helpers/HuanghunBubbleStyleHelper.java |
| `NameOrder` | nameOrder | Int | 1 | 2 | org/telegram/messenger/ContactsController.java, org/telegram/ui/GroupCreateActivity.java |
| `MapPreviewProvider` | mapPreviewProvider | Int | 0 | 5 | org/telegram/messenger/AndroidUtilities.java, org/telegram/ui/ArticleViewer.java, org/telegram/ui/PopupNotificationActivity.java |
| `showAddToSavedMessages` | showAddToSavedMessages | Bool | true | 1 | org/telegram/ui/ChatActivity.java |
| `showReport` | showReport | Bool | false | 3 | org/telegram/ui/ChatActivity.java, org/telegram/ui/TopicsFragment.java, org/telegram/ui/Components/AlertsCreator.java |
| `showViewHistory` | showViewHistory | Bool | true | 1 | org/telegram/ui/ChatActivity.java |
| `showAdminActions` | showAdminActions | Bool | true | 1 | org/telegram/ui/ChatActivity.java |
| `showChangePermissions` | showChangePermissions | Bool | true | 1 | org/telegram/ui/ChatActivity.java |
| `showDeleteDownloadedFile` | showDeleteDownloadedFile | Bool | true | 1 | org/telegram/ui/ChatActivity.java |
| `showMessageDetails` | showMessageDetails | Bool | true | 2 | org/telegram/ui/ChatActivity.java, org/telegram/ui/Stories/PeerStoriesView.java |
| `showTranslate` | showTranslate | Bool | true | 1 | org/telegram/ui/ChatActivity.java |
| `showRepeat` | showRepeat | Bool | true | 1 | org/telegram/ui/ChatActivity.java |
| `showShareMessages` | showShareMessages | Bool | false | 1 | org/telegram/ui/ChatActivity.java |
| `showMessageHide` | showMessageHide | Bool | false | 1 | org/telegram/ui/ChatActivity.java |
| `ActionBarDecoration` | actionBarDecoration | Int | 0 | 1 | org/telegram/ui/ActionBar/ActionBar.java |
| `stickerSize` | stickerSize | Float | 14.0f | 4 | org/telegram/ui/PhotoViewer.java, org/telegram/ui/Cells/ChatActionCell.java, org/telegram/ui/Cells/ChatMessageCell.java |
| `UnlimitedFavoredStickers` | unlimitedFavedStickers | Bool | false | 1 | org/telegram/messenger/MediaDataController.java |
| `UnlimitedPinnedDialogs` | unlimitedPinnedDialogs | Bool | false | 2 | org/telegram/messenger/MessagesController.java, org/telegram/ui/DialogsActivity.java |
| `UnlimitedDialogFilters` | unlimitedDialogFilters | Bool | true | 1 | org/telegram/ui/FiltersSetupActivity.java |
| `OpenArchiveOnPull` | openArchiveOnPull | Bool | false | 1 | org/telegram/ui/DialogsActivity.java |
| `HideKeyboardOnChatScroll` | hideKeyboardOnChatScroll | Bool | false | 1 | org/telegram/ui/ChatActivity.java |
| `EmojiUseDefault` | useSystemEmoji | Bool | false | 3 | org/telegram/messenger/Emoji.java, org/telegram/messenger/SharedConfig.java, tw/nekomimi/nekogram/helpers/remote/EmojiHelper.java |
| `RearVideoMessages` | rearVideoMessages | Bool | false | 0 |  |
| `HideAllTab` | hideAllTab | Bool | false | 2 | org/telegram/ui/DialogsActivity.java, org/telegram/ui/Components/FilterTabsView.java |
| `sort_by_unread` | sortByUnread | Bool | false | 0 |  |
| `sort_by_unmuted` | sortByUnmuted | Bool | true | 0 |  |
| `sort_by_user` | sortByUser | Bool | true | 0 |  |
| `sort_by_contacts` | sortByContacts | Bool | true | 0 |  |
| `DisableSystemAccount` | disableSystemAccount | Bool | false | 1 | org/telegram/messenger/ContactsController.java |
| `SkipOpenLinkConfirm` | skipOpenLinkConfirm | Bool | false | 3 | org/telegram/messenger/AndroidUtilities.java, org/telegram/ui/ChannelAdminLogActivity.java, org/telegram/ui/Components/AlertsCreator.java |
| `ShowIdAndDc` | showIdAndDc | Bool | true | 0 |  |
| `cache_path` | cachePath | String | "" | 3 | org/telegram/messenger/AndroidUtilities.java, org/telegram/messenger/FilesMigrationService.java, org/telegram/messenger/ImageLoader.java |
| `customSavePath` | customSavePath | String | "黄昏" | 3 | com/Huanghun/HuanghunDefaultSettings.java, com/radolyn/ayugram/AyuConstants.java, org/telegram/messenger/MediaController.java |
| `translationProvider` | translationProvider | Int | 1 | 9 | com/Huanghun/HuanghunDefaultSettings.java, org/telegram/messenger/TranslateController.java, org/telegram/ui/Components/ChatActivityEnterView.java |
| `TransToLang` | translateToLang | String | "" | 12 | org/telegram/messenger/TranslateController.java, org/telegram/ui/ChatActivity.java, org/telegram/ui/PhotoViewer.java |
| `TransInputToLang` | translateInputLang | String | "en" | 1 | tw/nekomimi/nekogram/translate/Translator.kt |
| `GoogleCloudTransKey` | googleCloudTranslateKey | String | "" | 2 | tw/nekomimi/nekogram/translate/source/GoogleAppTranslator.kt, tw/nekomimi/nekogram/translate/source/GoogleCloudTranslator.kt |
| `HuanghunBlockNonContacts` | huanghunBlockNonContacts | Bool | false | 1 | tw/nekomimi/nekogram/helpers/HuanghunExtensionHelper.java |
| `HuanghunBlockMutualGroupMessages` | huanghunBlockMutualGroupMessages | Bool | false | 3 | org/telegram/ui/ChatActivity.java, org/telegram/ui/Cells/DialogCell.java, tw/nekomimi/nekogram/helpers/MessageHelper.java |
| `HuanghunBlockedKeywords` | huanghunBlockedKeywords | String | "海外bc\n安全验证\n兼职刷单\n加微信\n高收益\nUSDT\n免费领取\n投资理财\n裸聊交友\n色情服务\n代办签证\n买粉买赞\n刷单返利\n博彩网站\n线上赌场\n同城约炮\n兼职招聘\n高薪诚聘\n数字货币\n币圈投资\n杀猪盘\n贷款代办\n办证刻章\n发票代开\n买赞买粉\n流量变现\n私密直播\n福利姬\n原声视频\n引流加V\nQQ群\n飞机群\nTG群\n加Q\n联系客服\n专业导师\n带单盈利" | 1 | tw/nekomimi/nekogram/helpers/HuanghunExtensionHelper.java |
| `HuanghunBuiltinCameraEnabled` | huanghunBuiltinCameraEnabled | Bool | false | 2 | org/telegram/ui/ChatActivity.java, org/telegram/ui/Components/ChatActivityEnterView.java |
| `HuanghunBuiltinVideoSound` | huanghunBuiltinVideoSound | Bool | true | 1 | org/telegram/ui/ChatActivity.java |
| `HuanghunBuiltinRoundVideo` | huanghunBuiltinRoundVideo | Bool | true | 2 | org/telegram/ui/ChatActivity.java, org/telegram/ui/Components/ChatActivityEnterView.java |
| `HuanghunBuiltinSquareVideo` | huanghunBuiltinSquareVideo | Bool | false | 2 | org/telegram/ui/ChatActivity.java, org/telegram/ui/Components/ChatActivityEnterView.java |
| `HuanghunVideoToGif` | huanghunVideoToGif | Bool | false | 2 | org/telegram/messenger/SendMessagesHelper.java, org/telegram/ui/ChatActivity.java |
| `HuanghunActiveZoneEnabled` | huanghunActiveZoneEnabled | Bool | true | 1 | tw/nekomimi/nekogram/helpers/HuanghunActiveZoneHelper.java |
| `HuanghunSpecialAttentionEnabled` | huanghunSpecialAttentionEnabled | Bool | false | 2 | org/telegram/ui/ChatActivity.java, tw/nekomimi/nekogram/helpers/MainTabsHelper.java |
| `HuanghunActiveZoneDirection` | huanghunActiveZoneDirection | Int | 0 | 1 | tw/nekomimi/nekogram/helpers/HuanghunActiveZoneHelper.java |
| `HuanghunActiveZoneTargetMode` | huanghunActiveZoneTargetMode | Int | 0 | 1 | tw/nekomimi/nekogram/helpers/HuanghunActiveZoneHelper.java |
| `HuanghunActiveZoneTargetUsers` | huanghunActiveZoneTargetUsers | String | "" | 1 | tw/nekomimi/nekogram/helpers/HuanghunActiveZoneHelper.java |
| `HuanghunActiveZonePeerScope` | huanghunActiveZonePeerScope | Int | 0 | 1 | tw/nekomimi/nekogram/helpers/HuanghunActiveZoneHelper.java |
| `HuanghunActiveZoneEmoji` | huanghunActiveZoneEmoji | String | "👍" | 1 | tw/nekomimi/nekogram/helpers/HuanghunActiveZoneHelper.java |
| `HuanghunLocalEditMessage` | huanghunLocalEditMessage | Bool | true | 1 | org/telegram/ui/ChatActivity.java |
| `HuanghunLocalEditTime` | huanghunLocalEditTime | Bool | true | 1 | org/telegram/ui/ChatActivity.java |
| `HuanghunLocalEditAvatar` | huanghunLocalEditAvatar | Bool | true | 1 | org/telegram/ui/ProfileActivity.java |
| `HuanghunLocalEditBio` | huanghunLocalEditBio | Bool | true | 1 | org/telegram/ui/ProfileActivity.java |
| `HuanghunLocalStars` | huanghunLocalStars | Long | 9999999L | 1 | org/telegram/ui/Stars/StarsIntroActivity.java |
| `HuanghunLocalGram` | huanghunLocalGram | Long | 9999999L | 0 |  |
| `HuanghunLocalStarsInitialized` | huanghunLocalStarsInitialized | Bool | false | 0 |  |
| `HuanghunLocalGramInitialized` | huanghunLocalGramInitialized | Bool | false | 0 |  |
| `HuanghunCallDefaultCamera` | huanghunCallDefaultCamera | Int | 1 | 1 | org/telegram/ui/VoIPFragment.java |
| `HuanghunCallVirtualCameraEnabled` | huanghunCallVirtualCameraEnabled | Bool | false | 2 | org/telegram/messenger/voip/VideoCapturerDevice.java, org/telegram/ui/VoIPFragment.java |
| `HuanghunCallVirtualVideoSound` | huanghunCallVirtualVideoSound | Bool | true | 2 | org/telegram/messenger/voip/HuanghunVirtualCameraAudioSource.java, org/telegram/messenger/voip/HuanghunVirtualCameraCapturer.java |
| `disableNotificationBubbles` | disableNotificationBubbles | Bool | false | 1 | org/telegram/messenger/NotificationsController.java |
| `TabTitleType` | tabsTitleType | Int | NekoXConfig.TITLE_TYPE_TEXT | 2 | org/telegram/ui/Components/FilterTabsView.java, tw/nekomimi/nekogram/folder/FolderIconHelper.java |
| `ConfirmAVMessage` | confirmAVMessage | Bool | false | 1 | org/telegram/ui/Components/ChatActivityEnterView.java |
| `AskBeforeCalling` | askBeforeCall | Bool | true | 0 |  |
| `DisableNumberRounding` | disableNumberRounding | Bool | false | 1 | org/telegram/messenger/LocaleController.java |
| `DnsType` | dnsType | Int | DNS_TYPE_DEFAULT | 2 | org/telegram/tgnet/ConnectionsManager.java, tw/nekomimi/nekogram/utils/DnsFactory.kt |
| `CustomDoH` | customDoH | String | "" | 1 | tw/nekomimi/nekogram/utils/DnsFactory.kt |
| `MediaPreview` | mediaPreview | Bool | true | 2 | org/telegram/ui/Cells/DialogCell.java, org/telegram/ui/Cells/GroupMedia.java |
| `DisableVibration` | disableVibration | Bool | false | 121 | androidx/recyclerview/widget/ItemTouchHelper.java, androidx/recyclerview/widget/RecyclerView.java, me/vkryl/android/ViewUtils.java |
| `AutoPauseVideo` | autoPauseVideo | Bool | false | 1 | org/telegram/ui/PhotoViewer.java |
| `DisableProximityEvents` | disableProximityEvents | Bool | false | 2 | org/telegram/messenger/MediaController.java, org/telegram/ui/Components/EarListener.java |
| `ignoreContentRestrictions` | ignoreContentRestrictions | Bool | true | 1 | org/telegram/messenger/MessagesController.java |
| `UseChatAttachEnterMenu` | useChatAttachMediaMenu | Bool | true | 2 | org/telegram/ui/ChatActivity.java, org/telegram/ui/Components/ChatActivityEnterView.java |
| `DisableLinkPreviewByDefault` | disableLinkPreviewByDefault | Bool | false | 3 | org/telegram/messenger/SendMessagesHelper.java, org/telegram/ui/ChatActivity.java, org/telegram/ui/Components/ChatActivityEnterView.java |
| `SendCommentAfterForward` | sendCommentAfterForward | Bool | true | 2 | org/telegram/ui/ChatActivity.java, org/telegram/ui/Components/ShareAlert.java |
| `DisableTrending` | disableTrending | Bool | true | 3 | org/telegram/messenger/MediaDataController.java, org/telegram/ui/Components/EmojiTabsStrip.java, org/telegram/ui/Components/EmojiView.java |
| `DontSendGreetingSticker` | dontSendGreetingSticker | Bool | true | 1 | org/telegram/ui/Components/ChatGreetingsView.java |
| `HideTimeForSticker` | hideTimeForSticker | Bool | false | 2 | org/telegram/ui/ChatActivity.java, org/telegram/ui/Cells/ChatMessageCell.java |
| `TakeGIFasVideo` | takeGIFasVideo | Bool | false | 1 | org/telegram/ui/PhotoViewer.java |
| `maxRecentStickerCount` | maxRecentStickerCount | Int | 20 | 1 | org/telegram/messenger/MediaDataController.java |
| `disableSwipeToNextChannel` | disableSwipeToNext | Bool | false | 1 | tw/nekomimi/nekogram/helpers/ChatsHelper.java |
| `disableSwipeToNextTopic` | disableSwipeToNextTopic | Bool | false | 1 | tw/nekomimi/nekogram/helpers/ChatsHelper.java |
| `disableChoosingSticker` | disableChoosingSticker | Bool | false | 1 | org/telegram/messenger/MessagesController.java |
| `hideGroupSticker` | hideGroupSticker | Bool | false | 1 | org/telegram/ui/Components/EmojiView.java |
| `rememberAllBackMessages` | rememberAllBackMessages | Bool | false | 1 | org/telegram/ui/ChatActivity.java |
| `hideSendAsChannel` | hideSendAsChannel | Bool | false | 1 | org/telegram/ui/Components/ChatActivityEnterView.java |
| `showSpoilersDirectly` | showSpoilersDirectly | Bool | false | 7 | org/telegram/messenger/MessageObject.java, org/telegram/messenger/NotificationsController.java, org/telegram/ui/Cells/ChatMessageCell.java |
| `Win32ExecutableFiles` | disableAutoDownloadingWin32Executable | Bool | true | 1 | tw/nekomimi/nekogram/utils/AndroidUtil.java |
| `ArchiveFiles` | disableAutoDownloadingArchive | Bool | true | 1 | tw/nekomimi/nekogram/utils/AndroidUtil.java |
| `customAudioBitrate` | customAudioBitrate | Int | 32 | 0 |  |
| `enhancedFileLoader` | enhancedFileLoader | Bool | false | 1 | org/telegram/messenger/FileLoadOperation.java |
| `uploadBoost` | uploadBoost | Bool | false | 1 | org/telegram/messenger/FileUploadOperation.java |
| `useOSMDroidMap` | useOSMDroidMap | Bool | false | 1 | org/telegram/messenger/ApplicationLoader.java |
| `mapDriftingFixForGoogleMaps` | mapDriftingFixForGoogleMaps | Bool | true | 0 |  |
| `localPremium` | localPremium | Bool | false | 5 | org/telegram/messenger/MessagesController.java, org/telegram/messenger/UserConfig.java, org/telegram/ui/FiltersSetupActivity.java |
| `UsePersianCalendar` | usePersianCalendar | Bool | false | 1 | org/telegram/messenger/LocaleController.java |
| `DisplayPersianCalendarByLatin` | displayPersianCalendarByLatin | Bool | false | 1 | tw/nekomimi/nekogram/shamsicalendar/PersianDate.java |
| `minimizedStickerCreator` | minimizedStickerCreator | Bool | false | 2 | org/telegram/messenger/MediaDataController.java, org/telegram/ui/Components/EmojiView.java |
| `sendReadMessagePackets` | sendReadMessagePackets | Bool | true | 4 | com/radolyn/ayugram/utils/AyuGhostUtils.java, com/radolyn/ayugram/utils/AyuState.java, org/telegram/messenger/SendMessagesHelper.java |
| `sendReadStoriesPackets` | sendReadStoriesPackets | Bool | true | 1 | com/radolyn/ayugram/utils/AyuGhostUtils.java |
| `sendOnlinePackets` | sendOnlinePackets | Bool | true | 3 | com/radolyn/ayugram/utils/AyuGhostUtils.java, org/telegram/ui/ProfileActivity.java, org/telegram/ui/Cells/UserCell.java |
| `sendUploadProgress` | sendUploadProgress | Bool | true | 1 | com/radolyn/ayugram/utils/AyuGhostUtils.java |
| `sendOfflinePacketAfterOnline` | sendOfflinePacketAfterOnline | Bool | false | 3 | com/radolyn/ayugram/utils/AyuGhostUtils.java, org/telegram/ui/ProfileActivity.java, org/telegram/ui/Cells/UserCell.java |
| `markReadAfterSend` | markReadAfterSend | Bool | true | 2 | com/radolyn/ayugram/utils/AyuGhostUtils.java, org/telegram/messenger/SendMessagesHelper.java |
| `showGhostInDrawer` | showGhostInDrawer | Bool | false | 3 | org/telegram/ui/DialogsActivity.java, org/telegram/ui/MainTabsActivity.java, org/telegram/ui/ProfileActivity.java |
| `showGhostModeStatus` | showGhostModeStatus | Bool | false | 2 | org/telegram/ui/DialogsActivity.java, org/telegram/ui/ActionBar/ActionBar.java |
| `sendReadMessagePacketsLocked` | sendReadMessagePacketsLocked | Bool | false | 0 |  |
| `sendReadStoriesPacketsLocked` | sendReadStoriesPacketsLocked | Bool | false | 0 |  |
| `sendOnlinePacketsLocked` | sendOnlinePacketsLocked | Bool | false | 0 |  |
| `sendUploadProgressLocked` | sendUploadProgressLocked | Bool | false | 0 |  |
| `sendOfflinePacketAfterOnlineLocked` | sendOfflinePacketAfterOnlineLocked | Bool | false | 0 |  |
