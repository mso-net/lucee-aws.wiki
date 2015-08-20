The easiest way to install this at present is to use CommandBox.  To install with CommandBox 2.1+ simply do the following.

1. `box install mso-net/lucee-aws --production`
2. Add the following to your Application.cfc
```
this.javaSettings = {
    loadPaths: [
        '/aws/aws-java-sdk/'
    ]
};
```

If you'd rather just do it manually though you can just clone this repository somewhere.  All files apart from /*.cfc and /aws-java-sdk/*.jar can be deleted.  In fact if you manually install the AWS Java SDK jars into your Lucee /lib directory then you can even delete /aws-java-sdk!