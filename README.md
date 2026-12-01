<!-- studio-header:start -->
<div align="center">

<a href="https://github.com/panghuli-studio"><img src="https://avatars.githubusercontent.com/u/314172019?v=4" alt="gofakes3" width="88" height="88"></a>

# gofakes3

**Panghuli Studio fork · OpenListTeam/gofakes3**

<a href="#overview">Overview</a> · <a href="https://github.com/panghuli-studio/gofakes3/issues">Issues</a> · <a href="#support">Support</a>

<a href="https://github.com/OpenListTeam/gofakes3"><img src="https://img.shields.io/badge/upstream-OpenListTeam%2Fgofakes3-8b5cf6?style=flat-square" alt="Upstream"></a>

</div>
<!-- studio-header:end -->

<a id="overview"></a>

## Upstream project

![Logo](/GoFakeS3.png)

[![Build Status](https://github.com/OpenListTeam/gofakes3/workflows/build/badge.svg)](https://github.com/OpenListTeam/gofakes3/actions?query=workflow%3Abuild)
[![Go Report Card](https://goreportcard.com/badge/github.com/OpenListTeam/gofakes3)](https://goreportcard.com/report/github.com/OpenListTeam/gofakes3)
[![GoDoc](https://pkg.go.dev/badge/github.com/OpenListTeam/gofakes3.svg)](https://pkg.go.dev/github.com/OpenListTeam/gofakes3)

This is a fork of [johannesboyne/gofakes3](https://github.com/johannesboyne/gofakes3)
mainly for use implementing the [OpenList serves3](https://doc.oplist.org/guide/advanced/s3) in
[OpenListTeam/OpenList](https://github.com/OpenListTeam/OpenList).

Notable differences:

* Use modified xml library to handle more control chars
* Func `getVersioningConfiguration` will return empty when unversioned
* New func in `backend` interface: `CopyObject`
* Support authentication with AWS Signature V4 
* Interfaces changed to take context

<a id="support"></a>

## Support Panghuli Studio maintenance

<!-- studio-support:start -->
<div align="center">

<a href="https://github.com/sponsors/panghuli-studio"><img src="https://img.shields.io/badge/GitHub-Sponsors-30363d?style=for-the-badge&amp;logo=githubsponsors&amp;logoColor=EA4AAA" alt="GitHub Sponsors" height="28"></a>
<a href="https://paypal.me/phenix3443"><img src="https://img.shields.io/badge/PayPal-00457C?style=for-the-badge&amp;logo=paypal&amp;logoColor=white" alt="PayPal" height="28"></a>
<a href="https://panghuli-studio.github.io/.github/sponsor/?open=wechat"><img src="https://img.shields.io/badge/WeChat-07C160?style=for-the-badge&amp;logo=wechat&amp;logoColor=white" alt="WeChat Pay" height="28"></a>
<a href="https://panghuli-studio.github.io/.github/sponsor/?open=alipay"><img src="https://img.shields.io/badge/Alipay-1677FF?style=for-the-badge&amp;logo=alipay&amp;logoColor=white" alt="Alipay" height="28"></a>

</div>
<!-- studio-support:end -->
