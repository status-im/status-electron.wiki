Component|Mobile|Electron|QT
---|---|---|---
Container|View <br />`react-native`|View<br /> `react-native-web`|View<br /> `status-im/react-native-desktop`
Label|Text <br />`react-native`|Text <br />`react-native-web`|Text <br />`status-im/react-native-desktop`
Image|Image <br />`react-native`|Image <br />`react-native-web`|Image <br />`status-im/react-native-desktop`
InputField|TextInput <br />`react-native`|TextInput <br />`react-native-web`|TextInput <br />`status-im/react-native-desktop`
Scroll|ScrollView<br /> `react-native`|ScrollView<br /> `react-native-web`|ScrollView <br />`status-im/react-native-desktop`
Touchable|TouchableHighlight <br />`react-native`|TouchableOpacity <br />`react-native-web`|TouchableHighlight <br />`status-im/react-native-desktop`
List|FlatList <br />`react-native`|div <br />`web`|FlatList <br />`status-im/react-native-desktop`
SVG|svg <br />`react-native-svg`|svg <br />`web`|Image <br />`status-im/react-native-desktop`
i18n|i18n <br />`react-native-i18n`|I18nManager`TBD`<br /> `react-native-web`|i18n <br />`status-im/react-native-i18n`
status-go|Status <br />`react-native-status`|status-go<br /> `status-nodejs`|???<br /> ???`status-im/react-native-desktop`
DB*|realm <br />`realm`|localStorage <br />`web`|realm <br />`status-im/realm-js`

* we want to get rid of realm on mobile, because we don't use how it was meant for, so it would be good to find solution for both desktop and mobile