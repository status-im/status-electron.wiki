Component|Mobile||Electron||QT||
---|---|---|---|---|---|---
Container|View|`react-native`|View|`react-native-web`|View|`react-native-desktop`
Label|Text|`react-native`|Text|`react-native-web`|Text|`react-native-desktop`
Image|Image|`react-native`|Image|`react-native-web`|Image|`react-native-desktop`
TextInput|TextInput|`react-native`|TextInput|`react-native-web`|TextInput|`react-native-desktop`
ScrollContainer|ScrollView|`react-native`|ScrollView|`react-native-web`|ScrollView|`react-native-desktop`
TouchableContainer|TouchableHighlight|`react-native`|TouchableOpacity|`react-native-web`|TouchableHighlight|`react-native-desktop`
List|FlatList|`react-native`|div|`web`|FlatList|`react-native-desktop`
SVG|svg|`react-native-svg`|svg|`web`|svg|???`react-native-desktop`
i18n|i18n|`react-native-i18n`|I18nManager`TBD`|`react-native-web`|i18n|???`react-native-desktop`
status-go|Status|`react-native-status`|status-go|`status-nodejs`|???|???`react-native-desktop`
DB*|realm|`realm`|localStorage|`web`|realm|???`react-native-desktop`

* - we want to get rid of realm on mobile, because we don't use how it was meant for, so it would be good to find solution for both desktop and mobile