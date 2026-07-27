source 'https://cdn.cocoapods.org/'

platform :ios, '12.0'

target 'MHAdSDKDemo' do
  # Comment the next line if you don't want to use dynamic frameworks
  use_frameworks! :linkage => :static

  # Pods for MHAdSDKDemo
  
  # ----- -----
  # 必须 - MH 广告SDK
  #推荐通过远程cocoapods方式直接接入。
  pod 'MHAdSDK', '~> 1.4.5'

  #核心库,必须添加
  pod 'ToBid-iOS-RC', '5.7.4'

  # 本地适配器
  pod 'MHAdSDK-ToBidAdapter', :path => './'
  #pod 'MHAdSDK-ToBidAdapter', '~> 1.0.1'

end

