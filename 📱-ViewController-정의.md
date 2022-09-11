# 📱 ViewController 정의

```swift
import UIKit

import SnapKit

class ViewController: BaseViewController {

    // MARK: - view

    private lazy var button: UIButton = { 
        $0.translatesAutoresizingMaskIntoConstraints = false
        return $0
    }(UIButton())

    // MARK: - property

    private let text: String = ""
    private let isShowing: Bool = true

    // MARK: - life cycle

    override func viewDidLoad() {
        super.viewDidLoad()
    }

    // MARK: - override func

    override func setupNavigationBar() {

    }

    override func setupAttributes() {
        // 배경위에 올리는 요소/view들 (배경색, 버튼 등)
        setupButton()
    }

    override func setupLayout() {
       // auto layout
    }
    
    // MARK: - private method

    private func setupButton() {

    }

    // MARK: - selectors
    
    @objc private func didTapSendButton() {
        dismiss(animated: true, completion: nil)
    }
...
...
}

extension ViewController {

}

// MARK: - UICollectionViewDelegate

extension ViewController {

}

```