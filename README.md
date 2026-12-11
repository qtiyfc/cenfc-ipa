name: Build CENFC IPA (Device)

on:
  workflow_dispatch:

permissions:
  contents: read

jobs:
  build-device-ipa:
    # 真机架构（arm64 iphoneos）、未签名 IPA。
    # 安装在真机前，仍需用你自己的 Apple 账号/证书重新签名。
    runs-on: macos-26
    timeout-minutes: 60

    steps:
      - name: Download CoreExtendedNFC 2.2.0 source
        run: |
          set -euo pipefail
          curl -fL -o source.zip \
            https://github.com/Lakr233/CoreExtendedNFC/archive/refs/tags/2.2.0.zip
          unzip -q source.zip
          mv CoreExtendedNFC-2.2.0 src

      - name: Show Xcode version
        run: xcodebuild -version

      - name: Generate BuildInfo
        working-directory: src
        run: ./Scripts/generate-build-info.sh "$GITHUB_WORKSPACE/src/Example"

      - name: Build CENFC for iOS device (unsigned)
        working-directory: src
        run: |
          xcodebuild \
            -project Example/CENFC.xcodeproj \
            -scheme CENFC \
            -configuration Release \
            -destination 'generic/platform=iOS' \
            -sdk iphoneos \
            -derivedDataPath "$GITHUB_WORKSPACE/DerivedData" \
            CODE_SIGNING_ALLOWED=NO \
            CODE_SIGNING_REQUIRED=NO \
            CODE_SIGN_IDENTITY= \
            build

      - name: Package IPA
        run: |
          set -euo pipefail
          APP="$(find "$GITHUB_WORKSPACE/DerivedData/Build/Products" -type d -path '*Release-iphoneos/CENFC.app' | head -n 1)"
          if [ -z "$APP" ]; then
            echo "Device CENFC.app not found" >&2
            exit 1
          fi
          rm -rf Payload CENFC-device-unsigned.ipa
          mkdir -p Payload
          cp -R "$APP" Payload/CENFC.app
          zip -qry CENFC-device-unsigned.ipa Payload
          ls -lh CENFC-device-unsigned.ipa

      - name: Upload IPA
        uses: actions/upload-artifact@v4
        with:
          name: CENFC-device-unsigned-ipa
          path: CENFC-device-unsigned.ipa
          if-no-files-found: error
