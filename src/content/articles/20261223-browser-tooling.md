---
title: 現在使っているブラウザツール（2026年12月）
description: ブックマークレットと拡張機能の話
published: 2026-12-23
tags: []
---


この記事は[TSG Advent Calendar 2026](https://adventar.org/calendars/13069)の23日目の記事です。22日目の記事はsashimingさんの自作キーボードにかんする記事（未公開）、24日目の記事はゆみやさんの「『旧支配者のキャロル』MVに使われてる画像の出典ぜんぶ探す」です。

## はじめに

ブラウザを使いやすくするために作った（LLM に生成させた）ツールのうち、割とよく使っているツールの話です。

## ブックマークレット

もうブックマークレット使っている人いないかもしれないけど、そういうものがあります。
ブラウザのブックマーク機能を使って実行できるので、portable で便利です。
アプリのインストールなどが厳しい環境でも簡単に利用できます。

ただ、ある種の脆弱性になりそうなので、ブックマークレットがブラウザ側で制限されるようにならないか、ヒヤヒヤしています。

### Document PiP

[こちらの記事](./20261001-document-pip-bookmarklet.md)でも紹介したブックマークレット。
ビデオ以外、サイト単位でPicture-in-Pictureができます。

```js
javascript:(async()=>{try {if (!('documentPictureInPicture' in window)) throw new Error('Document PiP %E9%9D%9E%E5%AF%BE%E5%BF%9C');const key = 'floating-pip-settings:v1:' + location.hostname;const s = {L:120,R:120,T:0,B:0,w:420,h:700};let storageOK = true;let raw = null;try { raw = localStorage.getItem(key); } catch (e) { storageOK = false; }if (raw) {try {const saved = JSON.parse(raw);for (const k of Object.keys(s)) {const n = Number(saved[k]);if (Number.isFinite(n) && n >= (k === 'w' || k === 'h' ?%20120%20:%200))%20s[k]%20=%20n;}}%20catch%20(e)%20{}}const%20w%20=%20await%20documentPictureInPicture.requestWindow({width:s.w,height:s.h,preferInitialWindowPlacement:true});const%20d%20=%20w.document;d.documentElement.style.cssText%20=%20%27margin:0;width:100%;height:100%;overflow:hidden%27;d.body.style.cssText%20=%20%27margin:0;width:100%;height:100%;overflow:hidden;background:white%27;const%20f%20=%20d.createElement(%27iframe%27);f.src%20=%20location.href;f.style.cssText%20=%20%27display:block;position:absolute;border:0%27;f.allow%20=%20%27clipboard-read;%20clipboard-write%27;const%20box%20=%20d.createElement(%27div%27);box.style.cssText%20=%20%27position:fixed;top:3px;right:5px;z-index:2147483647;display:grid;grid-template-columns:auto%20auto;gap:2px;opacity:.25;transition:opacity%20.15s%27;box.onmouseenter%20=%20box.onfocusin%20=%20()%20=%3E%20box.style.opacity%20=%20%27.95%27;box.onmouseleave%20=%20box.onfocusout%20=%20()%20=%3E%20{%20if%20(!box.matches(%27:hover%27)%20&&%20!box.contains(d.activeElement))%20box.style.opacity%20=%20%27.25%27;%20};const%20save%20=%20()%20=%3E%20{if%20(w.innerWidth%20%3E=%20120%20&&%20w.innerHeight%20%3E=%20120)%20{s.w%20=%20Math.round(w.innerWidth);s.h%20=%20Math.round(w.innerHeight);}if%20(storageOK)%20{try%20{%20localStorage.setItem(key,JSON.stringify(s));%20}%20catch(e)%20{%20storageOK%20=%20false;box.title=%27localStorage%20%E3%81%AB%E4%BF%9D%E5%AD%98%E3%81%A7%E3%81%8D%E3%81%BE%E3%81%9B%E3%82%93%27;%20}}};const%20update%20=%20()%20=%3E%20{f.style.left%20=%20-s.L%20+%20%27px%27;f.style.top%20=%20-s.T%20+%20%27px%27;f.style.width%20=%20`calc(100%%20+%20${s.L+s.R}px)`;f.style.height%20=%20`calc(100%%20+%20${s.T+s.B}px)`;};for%20(const%20k%20of%20[%27L%27,%27R%27,%27T%27,%27B%27])%20{const%20label%20=%20d.createElement(%27label%27);label.style.cssText%20=%20%27display:flex;align-items:center;gap:1px;padding:1px%202px;border-radius:4px;background:rgba(0,0,0,.45);color:white;font:10px%20sans-serif%27;const%20name%20=%20d.createElement(%27span%27);name.textContent%20=%20k;const%20input%20=%20d.createElement(%27input%27);input.type%20=%20%27number%27;input.min%20=%20%270%27;input.max%20=%20%272000%27;input.step%20=%20%275%27;input.value%20=%20s[k];input.title%20=%20k%20+%20%27%E6%96%B9%E5%90%91%E3%81%AE%E3%82%AF%E3%83%AD%E3%83%83%E3%83%97%E9%87%8F%20(px)%27;input.style.cssText%20=%20%27width:35px;height:16px;box-sizing:border-box;padding:0%202px;border:0;background:transparent;color:white;font:10px%20sans-serif;text-align:right;outline:none%27;input.oninput%20=%20()%20=%3E%20{%20s[k]%20=%20Math.min(2000,Math.max(0,Number(input.value)||0));update();save();%20};label.append(name,input);box.append(label);}if%20(!storageOK)%20box.title%20=%20%27%E3%81%93%E3%81%AE%E3%83%9A%E3%83%BC%E3%82%B8%E3%81%A7%E3%81%AF%20localStorage%20%E3%81%AB%E4%BF%9D%E5%AD%98%E3%81%A7%E3%81%8D%E3%81%BE%E3%81%9B%E3%82%93%27;d.body.append(f,box);update();w.addEventListener(%27resize%27,save);w.addEventListener(%27pagehide%27,save);save();}%20catch%20(e)%20{%20alert(%27PiP%20%E3%82%92%E9%96%8B%E3%81%91%E3%81%BE%E3%81%9B%E3%82%93%E3%81%A7%E3%81%97%E3%81%9F:%20%27+e.message);%20}})();
```

なお、PiPができるサイトでもメニューがなかったり分かりづらかったりすることがあるので、Video専用のPiPブックマークレットも用意しています。

```js
javascript:(()=>{const v=[...document.querySelectorAll('video')].find(v=>!v.paused&&!v.ended)||document.querySelector('video');if(!v)return alert('動画が見つかりません');if(v.requestPictureInPicture){(document.pictureInPictureElement===v?document.exitPictureInPicture():v.requestPictureInPicture()).catch(e=>alert(e.message))}else if(v.webkitSupportsPresentationMode?.(%27picture-in-picture%27)){v.webkitSetPresentationMode(v.webkitPresentationMode===%27picture-in-picture%27?%27inline%27:%27picture-in-picture%27)}else alert(%27PiP非対応のブラウザです%27)})();
```

### Internet Archive 遷移

リンク切れのサイトで使います。

```js
javascript:location.href='http://web.archive.org/*/'+location.href;
```

### cp

markdownリンクをコピーするブックマークレットです。

```js
javascript:(()=>{var d=document,b=d.body,c=d.createElement.bind(d),t=c("p"),p=c('p');p.style.userSelect='auto';t.appendChild(p).textContent=`[${d.title}](${location.href})`;b.appendChild(t);d.getSelection().selectAllChildren(t);d.execCommand("copy");b.removeChild(t)})()
```

## 拡張機能

サイト横断でデータを保持したかったり、自動で動いてほしかったり、ウェブサイトではなくブラウザの機能（sidePanel APIなど）を利用したいときは拡張機能を使っています。

### wakizukue（自作）

[sasakiy84/wakizukue-browser-extension](https://github.com/sasakiy84/wakizukue-browser-extension)です。


![wakizukue の画面、右側がサイドパネル](./img/20261223-browser-tooling/wakizukue.png)

Web サイトをブラウザーの右サイドパネルに表示するのですが、ブラウザの画面分割と以下の点が違います。

1. メインパネルのタブを切り替えてもサイトパネルの表示サイトは保持されます
2. サイトパネルでリンクを開くとメイン画面でそのサイトが開きます


1 の何が嬉しいかというと、たとえばいろんな調べ物をしながらサイドパネル側でメモ用のアプリを開いて書き込んでいくというのがしやすいです。
OSで二つのウインドウを並べることでも同じようなことができますが、ウインドウを切り替えたら別のコンテキストに行きたいときなどは、ブラウザで完結するこちらの拡張機能の挙動のほうが便利です。
2 はサイドパネルでリンクのリストのスプレッドシートみたいなものを開いて、リンク先とデータシートの内容の整合性に問題がなければスプレッドシートに記入する、みたいなタスクをしているときに便利です。これはSide Panel APIのサイドパネルじゃないとできない挙動です。

ただ、サイドパネルにはiframeでサイトを埋め込んでいるので、うまく動かないサイトがあるのが難点です。

### ブラウザ記録、fav（tampermonkey）

サーバーに簡易的なAPIを立てておいて、新しいサイトを開いたときにそのサイトのURLとタイトルを送信して記録する、ということをしています。
ついでに、右下に小さいボタンをつけておいて、favもできるようにしてあります。

ブラウザの履歴機能がありますが、なぜか履歴がきちんととれていないことがあったり、検索UIが使いにくかったり、いろんな端末で別のブラウザを使っていたりして集約が面倒だったりするので、作って良かったと思っています。
ウェブを常時活用しているような人間なので、エージェント用のAPIも用意して集計させたり要約させたりすれば、簡易的な行動ログにもなります。

### Antigravity Remote Control ダッシュボードの title 変更（tampermonkey）
antigravityのremote-controlのダッシュボードサイトのタイトルは、なんと全部「Antigravity」です。
私は5つくらいのコンテナで`agy remote-control serve`をしているのですが、接続先切り替えも結構面倒臭いため、接続先ごとにタブを開くようにしており、そうするとダッシュボードのタイトルがコンテナごとに同じになってしまい、どのタブがどのコンテナのものかわかりにくくなってしまいます。
それに対処するために、タブのタイトルを接続先ごとに変えるユーザースクリプトを書きました。

```js
// ==UserScript==
// @name         Antigravity Instance Name as Tab Title
// @namespace    http://tampermonkey.net/
// @version      2.1
// @match        https://*/*
// @run-at       document-idle
// @grant        none
// ==/UserScript==

(function () {
    'use strict';

    const ORIGIN = 'https://antigravity.google.com';
    const SELECTOR = 'button[data-testid="instance-selector-trigger"]';
    const SUFFIX = ' - agy';
    const MSG_TYPE = 'AGY_SET_TAB_TITLE';

    if (window === window.top) {
        if (location.origin !== ORIGIN) return;

        let latest = '';
        const apply = () => {
            if (!latest || !location.pathname.startsWith('/r/')) return;
            const title = `${latest}${SUFFIX}`;
            if (document.title !== title) document.title = title;
        };

        window.addEventListener('message', (e) => {
            if (e.data?.type === MSG_TYPE && e.data.title) {
                latest = e.data.title;
                apply();
            }
        });

        setInterval(apply, 1000);
        return;
    }

    const inAntigravity = location.ancestorOrigins
        ? Array.from(location.ancestorOrigins).includes(ORIGIN)
        : document.referrer.startsWith(ORIGIN);

    if (!inAntigravity) return;

    const send = () => {
        const title = document.querySelector(SELECTOR)?.getAttribute('title')?.trim();
        if (title) window.top.postMessage({ type: MSG_TYPE, title }, ORIGIN);
    };

    send();
    setInterval(send, 1000);
})();
```

まあそのうち公式が対応してくれる気がしますが。
