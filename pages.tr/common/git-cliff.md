# git cliff

> Git geçmişinden özelleştirilebilir bir değişiklik günlüğü oluşturur.
> Daha fazla bilgi için: <https://git-cliff.org/docs/usage/args/>.

- Git deposundaki tüm commit'lerden bir değişiklik günlüğü oluştur ve `CHANGELOG.md` dosyasına kaydet:

`git cliff >{{CHANGELOG.md}}`

- En son etiketli sürümün değişiklik günlüğünü standart çıktıya yaz:

`git cliff {{[-l|--latest]}}`

- Seçili etikete ait commit'lerden bir değişiklik günlüğü oluştur (önce `git checkout` ile o etikete geç):

`git cliff --current`

- Henüz etiketli bir sürüme dahil edilmemiş commit'lerden bir değişiklik günlüğü oluştur:

`git cliff {{[-u|--unreleased]}}`

- Varsayılan yapılandırmayı geçerli dizindeki `cliff.toml` dosyasına yaz:

`git cliff {{[-i|--init]}}`
