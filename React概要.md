# コンポーネントの作り方

まず，index.htmlの`body`内に以下のようにidが`root`に設定された`div`タグが存在する．
```html
<div id="root"></div>
```

この`div`タグをindex.jsで以下のようにrenderする．
```javascript
ReactDOM.render(
  <React.StrictMode>
    <App />
  </React.StrictMode>,
  document.getElementById('root')
);
```
`ReactDOM#render`メソッドの第一引数が載せたいコンポーネント，第二引数がindex.html内の要素となる．

コンポーネントの作り方は，以下の2種類存在する．

## 関数コンポーネント

```javascript
function Example(props) {
  // You can use Hooks here!
  return <div />;
}
```

## クラスコンポーネント

```javascript
class Example extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      count: 0
    };
  }

  render() {
    return (
      <div>
        <p>You clicked {this.state.count} times</p>
        <button onClick={() => this.setState({ count: this.state.count + 1 })}>
          Click me
        </button>
      </div>
    );
  }
}
```