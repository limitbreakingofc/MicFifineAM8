# Fifine AM8 • Voz (PipeWire Controller)

Backup da cadeia de áudio de voz do microfone **Fifine AM8** configurada no **PipeWire Controller** (`pipewire-control-center`).

## O que está incluído

- `chains/fifine-am8-voz.json` — Definição da cadeia no PipeWire Controller (HPF 70 Hz, DeepFilterNet, EQ, de-esser, expansão, compressão e limiter).
- `generated/fifine-am8-voz.conf` — Arquivo `libpipewire-module-filter-chain` gerado para o PipeWire.
- `systemd/pwctl-chain@.service` — Serviço de usuário do systemd que inicia a cadeia com o PipeWire.

## Dependências necessárias no novo sistema (Arch / CachyOS)

```bash
pacman -S pipewire-control-center deepfilternet-ladspa lsp-plugins-ladspa
```

Plugins LADSPA usados pela cadeia:
- `/usr/lib/ladspa/libdeep_filter_ladspa.so` (`deepfilternet-ladspa`)
- `/usr/lib/ladspa/lsp-plugins-ladspa.so` (`lsp-plugins-ladspa`)

## Como restaurar

```bash
mkdir -p ~/.config/pipewire-controller/chains \
         ~/.config/pipewire-controller/generated \
         ~/.config/systemd/user

cp chains/fifine-am8-voz.json ~/.config/pipewire-controller/chains/
cp generated/fifine-am8-voz.conf ~/.config/pipewire-controller/generated/
cp systemd/pwctl-chain@.service ~/.config/systemd/user/

systemctl --user daemon-reload
systemctl --user enable --now pwctl-chain@fifine-am8-voz.service
```

> **Nota:** Se o ID USB do microfone (`target.object`) mudar na nova instalação, basta ajustar o dispositivo alvo no **PipeWire Controller** ou atualizar `target.object` em `fifine-am8-voz.json` / `fifine-am8-voz.conf`.
