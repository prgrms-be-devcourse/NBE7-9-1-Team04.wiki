## 네이밍 규칙
### 컴포넌트: PascalCase
```jsx
// ✅ 올바른 예시
const UserProfile = () => {
    return <div>사용자 프로필</div>;
};

const MenuCard = ({ menu, onSelect }) => {
    return (
        <div className="menu-card">
            <h3>{menu.name}</h3>
            <p>{menu.price}</p>
        </div>
    );
};

// ❌ 잘못된 예시
const userProfile = () => { };
const menu_card = () => { };
```
