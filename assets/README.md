# Video assets — Le Bistro Indien

The site loads videos **local-first** (`assets/*.mp4`) and automatically falls back
to the hosted Higgsfield/Seedance renders on CloudFront if the local files are absent,
so the site works out of the box.

For best performance and permanence, download the final renders into this folder
(the CDN links may not live forever):

| File | Clip | Source |
|---|---|---|
| `hero-fire.mp4` | Ribeye searing over open flame (hero scrub) | https://d8j0ntlcm91z4.cloudfront.net/user_3GAJJnOlMngfkgEVQDWdpB2mrmd/hf_20260707_080614_c2a495d9-4740-44ec-97f8-786e5a592f93.mp4 |
| `dishes.mp4` | Indian dishes spread on slate (story section) | https://d8j0ntlcm91z4.cloudfront.net/user_3GAJJnOlMngfkgEVQDWdpB2mrmd/hf_20260707_080622_d4d11b75-dc0f-420c-b066-d249058155e5.mp4 |
| `craft.mp4` | Chef's hands plating, overhead (private dining) | https://d8j0ntlcm91z4.cloudfront.net/user_3GAJJnOlMngfkgEVQDWdpB2mrmd/hf_20260707_080639_72abe491-7c95-4161-9549-83dc08e76b21.mp4 |

All clips: Seedance 2.0, std mode, 1080p, 16:9, 8 s, no audio.

`*.mp4` files are gitignored by default; run `git add -f assets/*.mp4` if you
want them committed to the repo.
