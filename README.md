## SNS 通知メール購読の確認手順

1. Stack 作成後、CloudFormation Outputs の `AlarmNotificationTopicArn` を確認
2. SNS コンソール → トピック → [購読] を確認
3. 登録したメールアドレスに "AWS Notification - Subscription Confirmation" という件名のメールが届く
4. メール本文の「Confirm subscription」ボタンをクリックして購読を承認する

※ この承認を行わないと、CloudWatch アラーム通知がメールに届きません。
